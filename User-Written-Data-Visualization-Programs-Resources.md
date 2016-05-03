# Programs written by [@wbuchanan](http://github.com/wbuchanan)
- [brewscheme](https://github.com/wbuchanan/brewscheme)

    `brewscheme` is more like a toolkit than a single program/command.  There are several different utilities that we'll discuss during the session that you can use to create more effective data visualizations more efficiently.

- [jsonio](https://github.com/wbuchanan/StataJSON)

    `jsonio` is only tangentially related, but started as a way to serialize a Stata dataset in a way that would be useful/helpful for creating web-based data visualizations.  Unlike loading the data from a .csv file, `jsonio` retains all of the metadata (e.g., variable labels, value labels, etc...) from the data set so they can be used when creating visualizations for the web.

- [libd3](https://github.com/wbuchanan/d3mata)

    `libd3` is a wrapper around the entire [D3.js](http://d3js.org) visualization library.  There are a few slight differences in the API between this and D3, but I tried as much as possible to keep the API as consistent as possible to minimize the amount of effort needed to convert working D3js graphics into Mata that could generate the same graph with any data.

- [libd3 examples](http://wbuchanan.github.io/d3mata-examples/)

    This repository contains just a couple of examples that were created directly in Stata.  There are only two examples now, but it includes code used to create a simple Stata program to create these types of graphs from end to end.

- [libhtml](https://github.com/wbuchanan/matahtml)

    `libhtml` is a Mata library that wraps HTML.  This allows users to generate HTML content directly from Stata and/or to include/embed HTML content creation in scripts/programs.  When combined with `libd3` you can generate HTML with interactive data visualizations relatively painlessly.

- [eda](https://github.com/wbuchanan/eda)

    `eda` is an experiment in fully automating exploratory data analysis processes.  Humans are still needed to interpret graphs and tables, but this command handles all of the graph and table creation for you.  

# Programs written by others
- [Other User Contributed Graphs](http://www.surveydesign.com.au/tipsusergraphs.html)

     There isn't one specific graph at the site above, but rather a great gallery showing a ton of different user-written commands you can use to generate different types of data visualizations.  