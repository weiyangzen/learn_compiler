# Research: sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p17-crash.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p17-crash.cpp`
Purpose: regression test for a former crash when array-new of `templ<int>[1][1]` failed to mark the destructor path as used. Important symbols are `non_trivial`, `templ<T>`, and `func()`. Integration/risk: codegen-only (`-emit-llvm-only`) stability test around destructor-use tracking for multi-dimensional array new.
