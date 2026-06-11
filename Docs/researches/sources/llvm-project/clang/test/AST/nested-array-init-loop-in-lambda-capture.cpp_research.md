# Research: sources/llvm-project/clang/test/AST/nested-array-init-loop-in-lambda-capture.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/nested-array-init-loop-in-lambda-capture.cpp`
Crash/regression test for lambda capture of a nested array under the experimental constant interpreter. It compares `%clang_cc1 -fexperimental-new-constant-interpreter` against the reference interpreter with `-verify`; no AST checking is done, so its integration role is pure “must not diagnose / must not crash” coverage for array capture and lambda invocation.
