# Research: sources/llvm-project/clang/test/SemaCXX/coreturn.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coreturn.cpp`
Purpose: baseline coroutine return-semantics test for `co_await`/`co_return` with multiple promise shapes. Important symbols are the `promise_void`, `promise_void_return_value`, `promise_float`, and `promise_int` families and the `std::coroutine_traits` specializations that map function signatures to those promises; the file mainly checks warnings for non-void coroutines that fail to return on all paths. Integration role is semantic mapping from return type to required promise hooks.
