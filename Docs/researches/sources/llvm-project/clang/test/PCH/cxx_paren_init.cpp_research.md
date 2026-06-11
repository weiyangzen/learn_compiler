# Research: sources/llvm-project/clang/test/PCH/cxx_paren_init.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx_paren_init.cpp`
Purpose: codegen regression for PCH round-trip of C++20 parenthesized aggregate/array/union initialization. Important symbols are global `S s = foo(1, 2);`, `U u = baz(3);`, and `bar(int,int)` with `int arr[4](i, j);`, with IR checks on zero-filling remaining array elements. Dependencies/integration: parenthesized init semantics and CodeGen. Risk/study note: array paren-init was a newer language feature and easy to mishandle.
