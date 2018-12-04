### Vue组件的多种写法
**全局注册**
* Vue.component('my-component-name', {
*   // ... 选项 ...
* })

**局部注册**
* var ComponentA = { /* ... */ }
* var ComponentB = { /* ... */ }
* var ComponentC = { /* ... */ }

* new Vue({
*   el: '#app',
*   components: {
*     'component-a': ComponentA,
*     'component-b': ComponentB
*   }
* })


