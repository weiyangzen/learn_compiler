# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-params.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-params.cpp`
- Purpose: validates coroutine parameter copying, lifetime, destruction, promise-constructor argument matching, and ABI-specific cases.
- Key items: `MoveOnly`, `MoveAndCopy`, `[[clang::trivial_abi]] TrivialABI`, template `dependent_params`, custom promise constructors, method-returning coroutine, MSVC-ABI `MSParm`; many checks for move construction into frame, later destruction, and promise ctor selection.
- Role/risk/study: this is the main parameter ABI/lifetime reference. Important study points are `!coro.outside.frame` allocas for original callee-destroyed params and delayed use of frame copies in the body.
