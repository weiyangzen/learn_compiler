# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p4-cxx14.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p4-cxx14.cpp`
- C++14/C++20/C++23 return-type deduction matrix for generic lambdas. It checks `auto`, `auto&`, and `decltype(auto)` return forms, dangling reference warnings, stricter C++23 errors, and multi-return deduction conflicts.
- Important symbols are `M`, `MRef`, `MPtr`, `MDeclType`, and helper tests `test_explicit_auto_return`, `test_multiple_returns`, `test_no_parameter_list`. Integration is lambda `operator()` return deduction across standards.
