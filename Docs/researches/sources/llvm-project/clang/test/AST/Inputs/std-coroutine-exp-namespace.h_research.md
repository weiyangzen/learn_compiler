# Research: sources/llvm-project/clang/test/AST/Inputs/std-coroutine-exp-namespace.h

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/Inputs/std-coroutine-exp-namespace.h`
- Purpose: lightweight experimental-namespace coroutine header for parser/Sema tests on older `std::experimental` coroutine APIs. It models `coroutine_traits`, `coroutine_handle`, and awaiter helpers over Clang builtins.
- Important symbols are `std::experimental::coroutine_handle<void>`, typed `coroutine_handle<Promise>`, `suspend_always`, and `suspend_never`, all forwarding to `__builtin_coro_*`. Integration role is test scaffolding for coroutine AST formation; risk is only that signatures/noexceptness must match the intended test scenarios.
