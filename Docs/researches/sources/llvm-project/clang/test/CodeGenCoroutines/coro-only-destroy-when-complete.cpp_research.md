# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-only-destroy-when-complete.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-only-destroy-when-complete.cpp`
- Purpose: verifies `[[clang::coro_only_destroy_when_complete]]` is attached and enables simplified destroy lowering.
- Key items: attributed return type `A`, promise type `A_promise_type`, coroutine `foo`, destructor objects `dtor`.
- Role/risk/study: optimization contract is strong: destroy is only valid on completed coroutines. If a runtime violates that, optimized destroy code may be unsound.
