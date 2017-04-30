1. ## Motivation
[React](https://facebook.github.io/react/) has been one of the most popular frameworks nowadays. It provides a declarative API so that developers don't have to worry about exactly what changes on every update. This is powered by React's "diffing" algorithm so that component updates are predictable while being fast enough for high-performance apps.

As states by [React blog](https://facebook.github.io/react/docs/reconciliation.html), the [state of the art algorithms](http://grfia.dlsi.ua.es/ml/algorithms/references/editsurvey_bille.pdf) have a complexity in the order of O(n3) where n is the number of elements in the tree, and they implemented a heuristic O(n) algorithm based on their heuristic assumptions.

We want to dig further into the real world performance comparison between React's Reconciliation algorithm and standard tree diff algorithms. Especially the performance improvement and whether the heuristics really apply to real world cases.

2. ## Related Work Xingan

3. ## Approach Description

    1. ### N^3 Yuan, Taoran, Zhihao

    2. ### N Shihao, Yiming

4. ## Evaluation

    1. ### Dataset Yuan, Taoran, Zhihao

    2. ### Metric Shihao, Yiming
