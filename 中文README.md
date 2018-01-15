# 数字键盘

[![Build Status](https://travis-ci.org/viclm/numeric-keyboard.svg?branch=master)](https://travis-ci.org/viclm/numeric-keyboard)

用于手机浏览器的虚拟数字键盘，同时包含了一个虚拟的文本框。为了让这个虚拟的文本框能够有原生的体验，他支持大部分的 HTML5 标准属性，并包含一个虚拟的闪烁光标。此外，虚拟键盘本身也可以单独和其他输入界面一起使用。

数字键盘拥有多个版本：纯 JavaScript 类，React 组件和 Vue 组件。

:movie_camera: [观看演示视频](https://fast.wistia.net/embed/iframe/f40gilnlxp) :sunny:


## 目录

- [安装](#安装)
- [使用](#使用)
- [键盘](#键盘)
- [贡献](#贡献)
- [许可证](#许可证)

## 安装

通过 yarn 安装
```shell
yarn add numeric-keyboard
```
配置 Webpack 使用恰当的版本
```javascript
resolve: {
  alias: {
    // 以 Vue 为例
    'numeric-keyboard$': 'numeric-keyboard/dist/numeric_keyboard.vue.js'
  }
},
```


## 使用

#### JavaScript
```javascript
// comming soon
```

#### React
```jsx
import { NumericInput } from 'numeric-keyboard'
class App extends React.Component {
  input(val) {
    ...
  },
  render() {
    return <div className="input">
      <label>Amount: </label>
      <NumericInput type="number" placeholder="touch to input" onInput={this.input.bind(this)} />
    </div>
  }
}
```

#### Vue
```vue
<template>
  <div class="input">
    <label>Amount: </label>
    <NumericInput placeholder="touch to input" v-model="amount" />
  </div>
</template>

<script>
  import { NumericInput } from 'numeric-keyboard'
  export default {
    components: {
      NumericInput
    },
    data() {
      return {
       amount: null
      }
    }
  }
</script>

```

### 选项/属性

文本框支持大部分标准属性，详情可参看 HTML 标准文档。

```javascript
// There are only two types: number and tel
// The layout propery for keyboard is inherit from it
type: {
  type:String,
  default: 'number'
},
autofocus: {
  type: Boolean,
  default: false
},
disabled: {
  type: Boolean,
  default: false
},
maxlength: {
  type: Number
},
name: {
  type: String
},
placeholder: {
  type: String
},
readonly: {
  type: Boolean,
  default: false
},
value: {
  type: [String, Number]
},
// Parse a regexp string or function to limit the input.
format: {
  type: [String, Function]
},
// Config the custom keyboard component which will be called when focus. The config detail is described bellow.
keyboard: {
  type: Object
}
```

### 回调函数/事件

#### `input`
当输入发生改变时会触发 `input` 事件，和原生输入框元素触发的事件不同，它的第一个参数并不是事件对象，而是输入框内文本的值。当使用原生 JavaScript 版本时，使用 `onInput()` 回调函数代替 `input` 事件。


## 键盘

键盘是一个独立的可插拔组件，通常它需要和一个输入的图形界面一起使用。

### 使用

#### Plain JavaScript
```javascript
import { NumericKeyboard } from 'numeric-keyboard'
new NumericKeyboard('.keyboard', {
  layout: 'tel',
  onpress(key) {
    ...
  }
})
```

#### React
```jsx
import { NumericKeyboard } from 'numeric-keyboard'
class App extends React.Component {
  press(key) {
    ...
  }
  render() {
    return <div className="keyboard">
      <NumericKeyboard layout="tel" onPress={this.press.bind(this)} />
    </div>
  }
}
```

#### Vue
```vue
<template>
   <div class="keyboard">
     <NumericKeyboard layout="tel" @press="press" />
   </div>
</template>

<script>
  import { NumericKeyboard } from 'numeric-keyboard'
  export default {
    components: {
      NumericKeyboard
    },
    methods: {
      press(key) {
        ...
      }
    }
  }
</script>
```

### 选项/属性

```javascript
// change the layout of keyboard
 layout: {
   type: [String, Array],
   default: 'number'
 },
 // change the style of keyboard
 theme: {
   type: [String, Object],
   default: 'default'
 },
 // change the label of submit button
 entertext: {
   type: String,
   default: 'enter'
 }
```

#### `layout`
有两种内置的布局： **number** 和 **tel** 对应两种标准输入类型。你可以自定义任何布局样式，数字键盘使用一个二维数组构建了一种表格布局，支持单元格合并。

##### number 布局
![number layout](https://raw.githubusercontent.com/viclm/numeric-keyboard/master/demo/snapshot_number.png)

##### tel 布局
![tel layout](https://raw.githubusercontent.com/viclm/numeric-keyboard/master/demo/snapshot_tel.png)

##### 自定义布局
```javascript
// the build-in number layout
import { keys } from 'numeric-keyboard'
[
  [
    {
      key: keys.ONE
    },
    {
      key: keys.TWO
    },
    {
      key: keys.THREE
    },
    {
      key: keys.DEL,
      rowspan: 2,
    },
  ],
  [
    {
      key: keys.FOUR
    },
    {
      key: keys.FIVE
    },
    {
      key: keys.SIX
    },
  ],
  [
    {
      key: keys.SEVEN
    },
    {
      key: keys.EIGHT
    },
    {
      key: keys.NINE
    },
    {
      key: keys.ENTER,
      rowspan: 2,
    },
  ],
  [
    {
      key: keys.DOT
    },
    {
      key: keys.ZERO
    },
    {
      key: keys.ESC
    },
  ],
]
```

#### `theme`
修改键盘主题样式，可全局修改或者只针对某个按键。目前只支持文字大小、文字颜色和背景颜色的修改，其他复杂的样式可直接覆盖 CSS 样式表。
```javascript
// the default style declaration
import { keys } from 'numeric-keyboard'
{
  global: {
    fontSize: '0.46rem',
    color: '#000000',
    backgroundColor: ['#ffffff', '#929ca8'], // specify a pair of colors for active pseudo class
    borderColor: '#cfd4da',
  },
  key: {
    [keys.ENTER]: {
      color: '#ffffff',
      backgroundColor: ['#007aff', '#0051a8'],
    },
  }
}
```

### 回调函数/事件

#### `press`
点击键盘按键时会触发 `press` 事件，它的第一个参数是刚刚点击过的按键。当使用原生 JavaScript 版本时，使用 `onPress()` 回调函数代替 `press` 事件。


## 贡献
欢迎一起参与开发，规范正在制定中...


## 许可证
Licensed under the MIT license.