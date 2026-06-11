# Research: sources/llvm-project/clang/test/AST/rdr6094103-unordered-compare-promote.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/rdr6094103-unordered-compare-promote.c`
Minimal AST sanity test for builtin unordered comparison promotion. The run line pipes dumped AST through `grep ImplicitCastExpr | count 4`, so the purpose is only to ensure the builtin `__builtin_isgreater(x, y)` inserts the expected number of implicit casts, especially promoting `double` to `long double`.
