import com.alibaba.fastjson.JSONObject;
import com.takeout.common.model.BaseResultObj;
import com.takeout.util.TakeoutApiWeb;
import org.apache.commons.lang3.StringUtils;
import org.apache.http.*;
import org.apache.http.client.HttpClient;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.impl.client.DefaultHttpClient;
import org.apache.http.message.BasicNameValuePair;
import org.apache.http.util.EntityUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Controller;
import org.springframework.util.CollectionUtils;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.UnsupportedEncodingException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * Created by xiaoming on 16-1-26.
 */

@Controller
@RequestMapping("/test")
public class TestAction {
    private static final Logger logger = LoggerFactory.getLogger(TestAction.class);

    private static String regex ="(http://t.cn/)[0-9a-zA-Z]{7}";

    /**
     * 测试
     *
     * @param
     * @param
     */
    @RequestMapping("test")
    @ResponseBody
    public String test(@RequestBody String content) {
        try {
            content = new String(content.getBytes("iso8859-1"),"utf-8");
            JSONObject contentObj = JSONObject.parseObject(content);
            String cotentStr = contentObj.getString("content");
            logger.info("content:" + content);
            find(regex,cotentStr);
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }

        return "index";
    }

    private static void find(final String regex,final String str){
        if(str.startsWith("https://m.longdai.com/shareRedReward") || str.startsWith("http://m.longdai.com/shareRedReward")){
            String hashCode = str.substring(str.indexOf("=")+1,str.length());
            test3(hashCode);
        }else{
            final Pattern patten = Pattern.compile(regex);
            final Matcher matcher = patten.matcher(str);
            while(matcher.find()){
                test2(matcher.group());
            }
        }

    }

    private static void test2(String url){
        if (StringUtils.isEmpty(url)) {
            return;
        }
        url = StringUtils.replace(url, " ", "%20");
        logger.info("post请求的url地址:" + url);
        try {
            HttpClient httpClient = new DefaultHttpClient();
            HttpPost method = new HttpPost(url);
            HttpResponse resultResponse = httpClient.execute(method);
            if(resultResponse.getStatusLine().getStatusCode() == 302){
                Header locationHeader = resultResponse.getFirstHeader("Location");
                if (locationHeader != null) {
                    String  location = locationHeader.getValue();
                    logger.info("location:"+location);
                    if(StringUtils.isEmpty(location) || -1 == location.indexOf("=")){
                        return;
                    }
                    String hashCode = location.substring(location.indexOf("=")+1,location.length());
                    test3(hashCode);
                }
            }

        } catch (Exception e) {
            logger.error("post请求出现异常,异常名称:" + e.getMessage() + ",请求url:" + url);
        }
    }

    public static void test3(String hashCode){
        logger.info("hashCode:"+hashCode);
        String finalUrl = "https://m.longdai.com/grabRedReward?shareRed="+hashCode+"&phone=15110088376";
        String result = TakeoutApiWeb.httpPostServerRunning(finalUrl,new HashMap<String, String>());
        JSONObject resultObj = JSONObject.parseObject(result);
        String code = (String) resultObj.get("code");
        if("200".equals(code)){
            logger.info("领取成功");
        }else{
            logger.info("领取失败");
        }
    }
