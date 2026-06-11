# Research: sources/llvm-project/clang/test/AST/regression-new-expr-crash.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/regression-new-expr-crash.cpp`
Crash/regression test mixing array `new` with a constant expression from a global array element and a separate lambda-in-`decltype` diagnostic. It uses `-fsyntax-only -verify`; the important point is that sema must reject the unevaluated lambda case while still safely handling the `new Foo[arr[0].a]` path.
