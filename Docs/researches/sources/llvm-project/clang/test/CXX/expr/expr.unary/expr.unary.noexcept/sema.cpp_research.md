# Research: sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.unary.noexcept/sema.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.unary/expr.unary.noexcept/sema.cpp`
Purpose: exhaustive semantic matrix for `noexcept` over expressions, calls, delete/new, conversions, `typeid`, `dynamic_cast`, and delayed template instantiation. The `P/N/B` macros make it a declarative truth table. Integration/risk: very broad coverage for exception-spec reasoning, especially legacy throw-specs and late-instantiated cases.
