# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-function-try-block.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-function-try-block.cpp`
- Purpose: verifies coroutine lowering inside a function-try-block.
- Key items: `task` promise type, `task f() try { co_return; } catch(...) {}`; checks suspend plumbing and `return_void`.
- Role/risk/study: function-try-blocks are structurally awkward for coroutine transformation; this ensures body lowering still emits normal coroutine return handling.
