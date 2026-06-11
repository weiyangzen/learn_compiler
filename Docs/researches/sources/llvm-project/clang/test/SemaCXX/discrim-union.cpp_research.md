# Research: sources/llvm-project/clang/test/SemaCXX/discrim-union.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/discrim-union.cpp`
Purpose: no-diagnostics test for a constexpr discriminated-union implementation using recursive unions, manual destruction, forwarding/move helpers, and typed access. Important symbols are `detail::either_impl`, wrapper `either<T...>`, constructors via `a<T>`/`an<T>`, and `get<N>/get<U>`. Integration role: exercises constant-evaluation and union member access patterns in user-level variant-like code; risk is subtle constexpr or union lifetime regressions.
