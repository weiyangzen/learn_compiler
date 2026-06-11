# Research: sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p2-cxx0x.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p2-cxx0x.cpp`
Purpose: tests C++11 placeholder-type deduction in `new auto` expressions. `only<T>` is used to pin the deduced pointer type, and the file covers parenthesized, placement-like `(auto)`, braced-init, and invalid multi-arg / empty-init cases. Integration/risk: parser + deduction behavior around `auto` in `new` is syntax-sensitive and easy to mis-handle.
