# Research: sources/linux/include/linux/sched/types.h

## Purpose
Defines the shared `struct task_cputime` container used to pass user, system, and total execution runtime counters together.

## Important APIs/Data Structures
Provides `struct task_cputime` with `stime`, `utime`, and `sum_exec_runtime` fields.

## Control Flow
No executable flow exists; users fill or sample the three counters as a coherent CPU-time bundle.

## Dependencies
Includes `linux/types.h` for fixed-width integer types.

## Integration Points
Used by cputime accounting, signal/thread-group CPU timers, process accounting, and scheduler runtime reporting.

## Risks
Fields are raw counters; callers must use appropriate locking or atomic snapshots from surrounding APIs when consistency matters.

## Test/Build Signals
Build signal is type availability for cputime users. Runtime validation belongs to cputime and POSIX CPU timer tests.
