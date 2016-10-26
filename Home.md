> [Wiki](Home) ▸ **文档**

__Vega__ 是一种 _可视化语法_: 一种描述和创建可视化的声明格式. 与其相比, 现有的其他语法 ([Wilkinson的Grammar of Graphics](http://books.google.com/books/about/The_Grammar_of_Graphics.html?id=_kRX4LoFfGQC), [Wickham的 ggplot2](http://ggplot2.org/) [Tableau的 VizQL](http://www.tableausoftware.com/products/technology), 和 [Vega-Lite](https://github.com/vega/vega-lite)) 专注于快速生成图表支持分析. 然而, 快速规范的系统也限制了用户的决定，给创建可视化图表增加了限制了. Vega 是更底层, 使你有机会更细致的掌控可视化设计. Vega的可视化模型设计密切的受到了 [Protovis](http://protovis.org) 、 [D3](http://d3js.org) 以及斯坦福大学、华盛顿大学的 [研究](http://idl.cs.washington.edu).

A Vega specification is simply a JSON object that describes an interactive visualization. A specification describes the data sets used, scale transforms and encoding algorithms, axes and legends, visual marks (rectangles, lines, shapes, etc) whose properties may depend on the data, and signals and predicates that modify the visualization in response to user interaction. In effect, Vega specifications can serve as a "file format" for custom visualization designs. These specifications may be read and interpreted by a runtime system to dynamically create visualizations, or a specification may be cross-compiled to provide a reusable visualization component, in the form of editable code for a specific visualization framework (such as D3).

While intended to be a general (platform-agnostic) specification, Vega has been primarily designed for creating web-based visualizations using HTML5 technologies such as Canvas and SVG (Scalable Vector Graphics). This focus has inevitably sculpted the specification language to the web domain.

## Overview

A Vega __specification__ is simply a [JSON](http://en.wikipedia.org/wiki/JSON) object that describes an interactive visualization design. We will refer to the top-level object as the _Visualization_ specification. A [[Visualization]] consists of basic properties (such as the width and height of the view) and definitions for: the [[Data]] to visualize, [[Scales]] that map data values to visual values, [[Axes]] and [[Legends]] that visualize these scales, graphical [[Marks]] (such as rectangles, circles, arcs, etc) that visualize the data, [[Signals]] to capture user interaction and [[Predicates]] to modify the visualization in response.

To start learning Vega, we recommend first working through the introductory __[Bar Chart Tutorial](Tutorial)__.

Next, you can explore the online examples in the __[Vega Editor](http://vega.github.io/vega-editor/)__ and read the more detailed documentation below.

## Specification Components

Documentation for each major component of a Vega specification can be found on these wiki pages:

| Page                | Description  |
| :------------------ | :------------|
| [[Visualization]]   |Top-level visualization properties.|
| [[Data]]            | Define and load data to visualize.|
| [[Data Transforms]] | Transform data prior to visualization.|
| [[Streaming Data]] | Operators and APIs to insert, update, and remove data tuples.|
| [[Scales]]          | Map data properties to visual properties using scales.|
| [[Axes]]            | Axes visualize scales for spatial encodings.|
| [[Legends]]         | Legends visualize scales for color, shape and size encodings.|
| [[Marks]]           | Visualize data using various graphical marks.|
| [[Group Marks]]     | A special kind of mark that can contain other marks.|
| [[Signals]]         | Dynamic variables to drive interactive behaviors.|
| [[Predicates]]      | *Deprecated.* Conditions (or "selections") to modify mark properties.|

### Vega API

Documentation for Vega API calls can be found on these wiki pages:

| Page                | Description  |
| :------------------ | :------------|
| [[Runtime]]         | Deploying and using the browser-based Vega runtime.|
| [[Streaming Data]] | Operators and APIs to insert, update, and remove data tuples.|
| [Web Embedding](Embed-Vega-Web-Components) | Embed interactive views and query widgets into web pages. |
| [[Headless Mode]]   | Server-side Vega using "headless" rendering.|