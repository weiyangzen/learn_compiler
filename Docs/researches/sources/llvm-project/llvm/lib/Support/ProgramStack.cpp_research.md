# Research: sources/llvm-project/llvm/lib/Support/ProgramStack.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/ProgramStack.cpp`
- Purpose: stack utilities for querying the current stack pointer, choosing default stack size, and running work on a fresh stack.
- Important symbols: `getStackPointer`, `getDefaultStackSize`, `runOnNewStack`.
- Dependencies/integration: uses compiler builtins or platform intrinsics plus `llvm::thread`; supports crash recovery and deep-recursion use cases.
- Risks/study notes: `runOnNewStack()` achieves a fresh stack by spawning a thread, not by switching stacks in-place. Unix default stack size comes from `getrlimit(RLIMIT_STACK)`.
