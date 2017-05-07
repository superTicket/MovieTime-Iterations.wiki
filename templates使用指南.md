# 基础
下面提到的变量都是thymeleaf模板变量.

如模板中有

`````<a th:href="@{/}" th:if="${username} != null" th:text="${username}"></a>`````

则在Controller中添加代码

`````model.addAttribute("username", "Alice");`````

渲染出的html为

`````<a th:href="/">Alice</a>`````

更多知识参考

[简易教程](http://blog.csdn.net/u012706811/article/details/52185345)

[官方文档](http://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#standard-expression-syntax)

# 各模板对应的模板变量
## homepage
* username - 用户名
* usericon_path - 用户头像地址
* bannerMovie_name - 海报电影名
* banner_path - 海报图像地址
* panelList - 下方Featured Movies Panel列表.

...

