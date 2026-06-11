# Research: sources/llvm-project/clang/test/CodeGenCoroutines/Inputs/coroutine-exp-namespace.h

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/Inputs/coroutine-exp-namespace.h`
Purpose: mock `<experimental/coroutine>` header used by coroutine CodeGen tests. Important symbols are `std::experimental::coroutines_v1::coroutine_traits`, `coroutine_handle<void>`, typed `coroutine_handle<Promise>`, `suspend_always`, and `suspend_never`, all built on `__builtin_coro_*`. Dependencies are Clang coroutine builtins, not the real standard library. Study note: this header intentionally provides just enough ABI surface for tests, so missing standard-library details are not bugs here.
