# Research: sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p2-cxx1z.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.new/p2-cxx1z.cpp`
Purpose: validates `new auto` / `new decltype(auto)` deduction rules as phrased through invented declarations, across C++14 and C++17. It distinguishes parenthesized single expressions from braced-init-list and nested-list failures. Integration/risk: this is a clean reference for placeholder deduction in `new`, especially error wording on initializer-list forms.
