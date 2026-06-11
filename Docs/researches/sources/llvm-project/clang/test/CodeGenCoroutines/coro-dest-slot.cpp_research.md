# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-dest-slot.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dest-slot.cpp`
- Purpose: confirms coroutine lowering eliminates redundant cleanup destination slot state.
- Key items: `coro` promise type, coroutine `f(int)`; checks only the expected phi nodes remain after initial/final suspend cases.
- Role/risk/study: internal CFG cleanliness test. The “risk” is CFG bloat or incorrect cleanup dispatch from residual `cleanup.dest.slot` artifacts.
