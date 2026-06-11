# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/mixed-constraints.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.id/mixed-constraints.cpp`
- Small C++20 constraints test where both the template-head constraint and trailing requires-clause must succeed. `foo<T>` requires a size range and then a stricter upper bound.
- `foo<char>`, `foo<char[9]>`, and `foo<char[20]>` deliberately demonstrate different failure notes. Integration is constraint diagnostics quality rather than syntax breadth.
