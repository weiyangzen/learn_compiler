# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-rvo.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-rvo.cpp`
Purpose: tests value-category propagation from `co_return` into `promise_type::return_value`, including move-only values, reference returns, conversion operators, derived-to-base conversions, and generic `return_value(U&&)` deduction. Important symbols are `MoveOnly`, `NoCopyNoMove`, `task<T>`, `RetThis`, and `generic_task<T>`. Integration role is coroutine return forwarding and binding correctness; study this file for lvalue/rvalue/ref-return subtleties.
