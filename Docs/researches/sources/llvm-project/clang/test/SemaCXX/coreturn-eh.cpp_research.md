# Research: sources/llvm-project/clang/test/SemaCXX/coreturn-eh.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coreturn-eh.cpp`
Purpose: verifies a coroutine using `co_return` inside `try`/`catch` compiles with exceptions enabled when the promise API is complete. Important symbols are `promise_void_return_value`, `VoidTagReturnValue::promise_type`, and the specialization of `std::coroutine_traits<void, T1>`. Integration role is EH-friendly coroutine formation rather than diagnostics.
