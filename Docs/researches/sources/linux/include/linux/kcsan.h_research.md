# Research: sources/linux/include/linux/kcsan.h

## Purpose
`kcsan.h` declares the public KCSAN runtime context and initialization API, while delegating explicit checks to `kcsan-checks.h`.

## Important APIs and Data Structures
With `CONFIG_KCSAN`, `struct kcsan_ctx` stores per-execution-context sanitizer state: disable counters, scoped-disable counter, number of next atomic operations, nestable and flat atomic region state, access mask, scoped access list, and optional weak-memory reorder access. `kcsan_init()` initializes the runtime.

## Control Flow
Tasks store a `kcsan_ctx` in `task_struct`; interrupts use internal per-CPU storage. Runtime check functions update and read this context to decide whether to sample/report accesses and how to classify atomic or scoped regions.

## Dependencies
The header depends on `linux/kcsan-checks.h` and `linux/types.h`, plus list definitions through included KCSAN check structures.

## Integration Points
Scheduler/task structures, interrupt runtime, sanitizer instrumentation, and KCSAN core all rely on `struct kcsan_ctx`. Disabled KCSAN builds expose a no-op `kcsan_init()`.

## Risks
The two atomic-region models are intentionally independent; collapsing them would break seqlock-style annotations. Context fields are fast-path-sensitive and must remain consistent with KCSAN core.

## Test/Build Signals
Build signals include `CONFIG_KCSAN` and `CONFIG_KCSAN_WEAK_MEMORY`. Runtime signals include KCSAN initialization, task context handling, interrupt context checks, and weak-memory reorder detection tests.
