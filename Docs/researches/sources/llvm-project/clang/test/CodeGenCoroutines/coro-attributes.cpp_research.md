# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-attributes.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-attributes.cpp`
- Purpose: verifies IR attribute attachment on coroutine functions and wrappers.
- Key items: coroutine `foo`, `llvm.coro.save`, generated wrappers `__await_suspend_wrapper__*`; checks `presplitcoroutine`, `nomerge`, and wrapper sample-profile attribute.
- Role/risk/study: attribute propagation matters to later optimization/pipeline behavior; wrapper functions are first-class ABI artifacts in coroutine lowering.
