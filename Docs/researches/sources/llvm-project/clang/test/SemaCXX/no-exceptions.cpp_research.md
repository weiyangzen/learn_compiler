# Research: sources/llvm-project/clang/test/SemaCXX/no-exceptions.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-exceptions.cpp`
Verifies `-fno-exceptions` rejects `throw` / `try` in direct and templated contexts while still allowing dead `if constexpr(false)` branches to suppress invalid constructs. `test0` also checks access-control behavior around `new Foo()` without exception cleanup needs. Integration point is Sema’s exception-disabled gating and template instantiation timing; risk is regressions in discarded-statement handling.
