# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-final-suspend-noexcept.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-final-suspend-noexcept.cpp`
Purpose: validates the rule that `co_await __promise.final_suspend()` must be non-throwing. Important symbols are the intentionally non-`noexcept` `std::suspend_always` members, `coro_t`, `correct_coro`, and `incorrect_coro`; diagnostics tie failures to `final_suspend()`, awaiter methods, or destructors lacking `noexcept`. Integration role is synthesized-final-suspend semantic checking.
