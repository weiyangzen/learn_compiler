# Research: sources/llvm-project/clang/test/SemaCXX/coro-lifetimebound.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coro-lifetimebound.cpp`
Purpose: tests Clang’s coroutine lifetime analysis driven by `[[clang::coro_lifetimebound]]`, `[[clang::coro_return_type]]`, `[[clang::coro_wrapper]]`, and `[[clang::coro_disable_lifetimebound]]`. Important symbols are `Co<T>::promise_type`, `foo_coro`, wrapper functions, lambda cases, member-coroutine cases, and by-value safe cases; diagnostics flag temporaries or stack addresses whose lifetime would not outlive the coroutine handle. Integration role is coroutine-specific warning analysis; risk is subtle and intentionally depends on whether parameters are by-reference, by-value, or opt-out wrappers.
