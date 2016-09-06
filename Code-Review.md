Quite a few improvements to take note of and you need a better understanding of the bootstrap framework. But small housecleaning first: 
- Firstly, don't put _commented_ out codes on github; if code is unnecessary, just _remove_ it. 
- place all sorts of `javascript` files at the bottom of the page after the `body` tag.
- you have unused `id` tags inside your html file 

Now about Bootstrap: 
- there is no need to use `container`, `row` and `column` class inside the `navbar` section of the framework. It can be done without using it. 
- there is particular way to use `container`, `row`, and `column` classes. To read up more on how that works you can read up the following link: [Bootstrap Grid 3 and Why it Works](http://www.helloerik.com/the-subtle-magic-behind-why-the-bootstrap-3-grid-works)
- the use of `container` and `container-fluid` is also dependent on the context. Read up here: [Fixed and Fluid Layout](http://www.codescratcher.com/bootstrap/fixed-and-fluid-layout-in-bootstrap/). For example, 
```
// this `<img>` should be wrapped around `container-fluid`
<!-- FIRST BANNER -->
  <img id="banner" src="img/topBanner.png" alt="topBanner" />

// this should be `container`
...
<!-- FIRST INLINE IMAGES ROW -->
  <div class="container-fluid">
    <div class="row" id="row2">
      <div class="col-xs-12 col-md-6" id="row2ImgLeft">
...
```
- for image tags to take up the entire `div` width there is a bootstrap class called `img-responsive`
- you should not nest `col` inside `col`. (look at the link at the top on how to make it work)
```
...
      <div class="row" id="row3">
        <div class="col-xs-12 col-md-6">
            <div class="col-xs-6 col-md-6 col-xxs">
              <img src="img/img2-1.jpg" class="imgInLine"/> <<-- class="img-responsive"
              <p class="textboxes">
...
// a case where `col` is missing completely. Refer to the link above.
...
<!-- Follow Microsoft -->
  <div class="container-fluid" id="row4Container">
    <div class="row inline-block" id="row4">
      <p id="textFollowMS" class="row4Elem inline-block">
...
```
Although you did use the bootstrap classes and grids, you still have to find out their proper usages. A few things are not aligned properly and some things are missing: proper search bar, play-pause buttons. But a good start to bootstrap usage. Try out different classes and different sections of the bootstrap on your future projects to find out new things and follow their proper usage as mentioned in their page. You can cut down on the `divs` which are not necessary by removing them one-by-one and checking their outcome. 
