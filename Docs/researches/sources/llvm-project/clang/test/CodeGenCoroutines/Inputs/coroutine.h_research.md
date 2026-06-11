# Research: sources/llvm-project/clang/test/CodeGenCoroutines/Inputs/coroutine.h

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/Inputs/coroutine.h`
Purpose: mock `<coroutine>` header for C++20 coroutine tests, including `noop_coroutine` support. Important symbols are `coroutine_traits`, generic and `void` handles, specialized `coroutine_handle<noop_coroutine_promise>`, `noop_coroutine()`, and awaiter types. Dependencies are Clang coroutine builtins such as `__builtin_coro_resume`, `__builtin_coro_promise`, and `__builtin_coro_noop`. Study note: compared with the experimental header, this one adds the standardized noop coroutine ABI surface.
