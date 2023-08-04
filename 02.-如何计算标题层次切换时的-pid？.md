计算标题切换层次时的 pid 也是 outline.js 计算标题层级，绘制生成标题导航的关键技术。还是以具体的文章标题示例来说明如何进行计算 pid：

```html
<article>
<h2>创作灵感</h2>
<h2>特点</h2>
<h2>安装说明</h2>
<h3>npm install</h3>
<h4>CDN 调用</h3>
<h5>调用本地JS文件</h3>
<h6>相对路径调用</h4>
<h3>使用说明</h2>
</article>
```

我们获取到的 heading 数组信息如下：

```js
// => [
//  <h2 />, // 0
//  <h2 />, // 1
//  <h2 />, // 2
//  <h3 />, // 3
//  <h4 />, // 4
//  <h5 />, // 5
//  <h6 />  // 6
// 下面的H3标题就是层次切换的标题
//  <h3 />  // 7
//]
```

根据前面介绍的算法逻辑，我们可以知道前一个 h6 标签的章节数据是这样的：

```js
[
// 省略其它的章节数据
{
  id: 6,
  pid: 5,
  level: 3,
  text: '相对路径调用',
  tagName: 'h6'
}
]
```

而当切换层级的前 h3 标签的章节数据也基本计算出来了，是这样的：

```js
[
// 省略其它的章节数据
// 前一个h6标题
{
  id: 6,
  pid: 5,
  level: 3,
  text: '相对路径调用',
  tagName: 'h6'
},
// 当前h3标题
{
  id: 7,
  pid: ?,
  level: 2,
  text: '使用说明',
  tagName: 'h3'
}
```

pid 目前没有计算出来，但是根据我们认为分析，它的 pid 应该是：&lt;h2&gt;安装说明&lt;/h2&gt;，而它的章节数据应该是：

```js
[
// 省略其它的章节数据
{
  id: 2,
  pid: -1,
  level: 1,
  text: '安装说明',
  tagName: 'h2'
}
]
```

不过这个是我们人工识别的，我们需要总结出识别（outline.js 中）的算法：

```
diff = 前一个标题 headingLevel - 当前标题 headingLevel
index = 当前标题 id

// 前一个标题
previous = chapters[index - 1]

Loop: 循环去前一个标题的 pid 索引的段落，以这个段落的 pid 循环 diff 次
pid = previous.pid
previous = chapters[pid]

// 与他层级相同的就获取到了最近的一个与当前 h3 相同层级的标题，然后取它的 pid
pid = previous.pid
```

再回到之前使用段落验证一下：

```js
// differ = 3
// => [
//  <h2 />, // 0
//  <h2 />, // 1
//  <h2 />, // 2
//  <h3 />, // 3
//  <h4 />, // 4  // 3 次 pid = previous.pid  => 3,  previous = chapters[3]，previous.pid = 2
//  <h5 />, // 5  // 2 次 pid = previous.pid  => 4,  previous = chapters[4] 
//  <h6 />  // 6  // 1 次 pid = previous.pid  => 5,  previous = chapters[5]
// 下面的H3标题就是层次切换的标题
// previous = chapters[7 - 1]
//  <h3 />  // 7 
//]
```

## _getChapterParentIdByDiffer() 实现

outline.js 实现计算跨层标题 pid 的方法是：_getChapterParentIdByDiffer() 。

### 优化前的实现

outline.js 3.0 早期版本的 _getChapterParentIdByDiffer() 方法就是这个算法逻辑的直接翻译：

```js
const _getChapterParentIdByDiffer = (chapters, differ, index) => {
  let pid

  // 最大只有 5 级的差距
  switch (differ) {
    case 2:
      pid = chapters[chapters[chapters[index - 1].pid].pid].pid
      break
    case 3:
      pid = chapters[chapters[chapters[chapters[index - 1].pid].pid].pid].pid
      break
    case 4:
      pid =
        chapters[
          chapters[chapters[chapters[chapters[index - 1].pid].pid].pid].pid
        ].pid
      break
    case 5:
      pid =
        chapters[
          chapters[
            chapters[chapters[chapters[chapters[index - 1].pid].pid].pid].pid
          ].pid
        ].pid
      break
    default:
      pid = chapters[chapters[index - 1].pid].pid
      break
  }

  return pid
}

export default _getChapterParentIdByDiffer
```

### 优化后的实现

不过总结的算法也指出了，根据 differ 的值循环查找前一个标题，所以最近调整了 _getChapterParentIdByDiffer() 方法，采用循环语句：

```js
const _getChapterParentIdByDiffer = (chapters, differ, index) => {
  let previous = chapters[index - 1]
  let pid
  let i

  for (i = 0; i < differ; i += 1) {
    pid = previous.pid
    previous = chapters[pid]
  }

  pid = previous.pid

  return pid
}

export default _getChapterParentIdByDiffer
```

OK，到此为止，我们获取到的 chapters 的章节数据已经能够支撑我们绘制出文章段落层次的导航了。不过为了更进一步优化导航体验，outline.js 还计算除了每个段落章节的 code，例如：3.1 和 4.1.1。

接下来就要介绍如何获取章节 code 的算法了。