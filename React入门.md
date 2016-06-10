# 课程介绍
1.React是14年F8大会提出

2.14年F8大会主题：“Rethinking Web App Development at Facebook.”

3.React之前Google提出的angular.js复杂的DOM ；不适用于复杂的站点；而React恰恰相反。

4.Raact的特点：1.React不是一个完整的MVC、MVVM框架；其只负责 view层。2.React跟Web components不冲突。3.React的特点就是“轻”。4.组件化的开发思路。

5.React应用场景：1.复杂场景下的高性能。2.重用组件库，组件组合。3.“赖”

6.附件：[ CSS3+JS 实现超炫的散列画廊特效](http://www.imooc.com/learn/366)；多拉爱梦说过：“你总是这样轻言放弃的话，无论过多久都只会原地踏步。”

7.前置知识：1.JS CSS基础 2.Sass，Compass 3.Yeoman,Grunt,Webpack 4.CommonJS,NodeJS 5.Git ,Github

8.如何成为一名优秀的程序员，记住三点哦：1.不管项目有多难，神马姿势都要上；2.团队中没有人帮；要借助外力，比如看视频、去Google啊、参与开源项目。3.积极要求进步；勇当三八红旗手。

# React的JSX与Style
1.[Facebook开源项目](https://code.facebook.com/)

2.一门新技术出来；学习无非是去它的官网[React官网](https://facebook.github.io/react/)

3.JSX(引入语法糖)

Style
改变字体颜色1.
className="alert-text"

.alert-text{
  color:red;
}
2.style={{color：'blue'}}
3.  render: function() {
  	var styleObj = {
    color:'red',
    fontSize:'44px'
    };
    return <div style={styleObj}>Hello {this.props.name}</div>;
  }
});
# React组件的生命周期和事件处理
1.React-Components-Lifecycle-----创建------消失
[React基础结构](https://github.com/xiupijiang/React/blob/master/React%E5%85%A5%E9%97%A8/React%E5%9F%BA%E7%A1%80%E7%BB%93%E6%9E%84.png)
[React-Components](https://github.com/xiupijiang/React/blob/master/React%E5%85%A5%E9%97%A8/React-Components.png)
[Lifecycle](https://github.com/xiupijiang/React/blob/master/React%E5%85%A5%E9%97%A8/Lifecycle.png)