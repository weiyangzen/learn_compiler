# Research: sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p2-cxx14.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p2-cxx14.cpp`
Purpose: continues `new auto` testing in C++14, especially pre-C++17 list-initialization diagnostics. It also checks `decltype(auto)` rejection for parenthesized initializer lists. Integration/risk: version-gated diagnostics matter here more than runtime semantics.
