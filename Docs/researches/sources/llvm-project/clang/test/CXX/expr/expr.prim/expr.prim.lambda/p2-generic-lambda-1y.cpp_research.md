# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2-generic-lambda-1y.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2-generic-lambda-1y.cpp`
- C++14 generic-lambda test covering prvalue binding, unevaluated operands, `typeid`, and implicit capture failures in generic lambdas. It mirrors the non-generic `p2.cpp` behavior with placeholder parameters.
- Important symbols are `prvalue()`, `unevaluated_operand`, and polymorphic `P`. Integration is generic lambda parsing plus the same unevaluated-operand rules as ordinary lambdas.
