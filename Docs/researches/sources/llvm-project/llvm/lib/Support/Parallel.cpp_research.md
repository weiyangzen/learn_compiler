# Research: sources/llvm-project/llvm/lib/Support/Parallel.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/Parallel.cpp`
- Purpose: thread-pool-backed parallel execution primitives, nested-task handling, jobserver integration, and `parallelFor`.
- Important symbols: global `parallel::strategy`, `ThreadPoolExecutor`, `TaskGroup`, `getDefaultExecutor()`, `parallelFor`, thread-local `threadIndex`.
- Dependencies/integration: depends on threading, `Jobserver`, `ManagedStatic` on Windows, and `Latch`; this is LLVM’s generic parallel work scheduler.
- Risks/study notes: work scheduling is LIFO, favoring locality over fairness. Nested `TaskGroup` destruction actively drains the queue to avoid deadlock. When threading is disabled or `ThreadsRequested == 1`, paths fall back to synchronous execution.
