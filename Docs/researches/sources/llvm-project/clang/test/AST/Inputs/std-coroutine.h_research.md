# Research: sources/llvm-project/clang/test/AST/Inputs/std-coroutine.h

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/Inputs/std-coroutine.h`
- Purpose: same idea as the experimental header, but for the standard `std` namespace coroutine API. It supplies the minimal library surface needed for Clang coroutine tests without depending on a system standard library.
- Important symbols mirror the experimental version: `std::coroutine_traits`, `coroutine_handle`, `suspend_always`, `suspend_never`, and builtin-based `promise()` / `from_promise()`. Integration role is parser/Sema fixture; notable difference from the experimental header is the `noexcept` decoration on awaiter methods.
