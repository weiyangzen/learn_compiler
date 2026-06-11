# Research: sources/llvm-project/clang/lib/Basic/Stack.cpp

Source group: `group-004852-1ea2a62bb738`
Grouped report: `Docs/researches/groups/group-004852-1ea2a62bb738_research.md`

## `sources/llvm-project/clang/lib/Basic/Stack.cpp`
- Purpose: tracks approximate thread-local stack usage and provides a slow path to rerun work on a fresh stack.
- Important symbols: `BottomOfStack`, `noteBottomOfStack`, `isStackNearlyExhausted`, `runWithSufficientStackSpaceSlow`.
- Configuration: uses `DesiredStackSize` from `Stack.h` and a fixed 256 KiB safety margin.
- Dependencies: LLVM `CrashRecoveryContext`, `ProgramStack`, thread-local storage.
- Integration role: low-level safety utility for recursive frontend operations that may otherwise overflow stack on deep inputs.
- Risks: heuristic depends on `llvm::getStackPointer()` semantics and a contiguous stack model; split-stack or unusual stack-growth models are only partially handled; if `BottomOfStack` is never initialized, checks silently do nothing.
- Study notes: the slow path preserves prior `BottomOfStack` around `RunSafelyOnNewStack`, which matters for nested or split-stack environments.
