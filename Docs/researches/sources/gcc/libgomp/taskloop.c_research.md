# Research: sources/gcc/libgomp/taskloop.c

## Purpose
Provides the runtime implementation of the OpenMP `taskloop` construct. The file is intentionally included twice by the build for `long` and `unsigned long long` loop-counter variants rather than being compiled standalone.

## Important APIs / Data Structures
The main entry point is `GOMP_taskloop`. It uses `struct gomp_thread`, `struct gomp_team`, `struct gomp_task`, and `struct gomp_taskgroup`, plus task flags such as `GOMP_TASK_FLAG_GRAINSIZE`, `GOMP_TASK_FLAG_STRICT`, `GOMP_TASK_FLAG_FINAL`, `GOMP_TASK_FLAG_NOGROUP`, and reduction-related flags.

## Control Flow
`GOMP_taskloop` first normalizes cancellation and semaphore constraints, computes iteration count from `start/end/step`, then derives `num_tasks`, `task_step`, and any special first-chunk size from `num_tasks` or grainsize settings. It either executes chunks undeferred in the encountering thread or allocates per-chunk task records, inserts them into parent/taskgroup/team queues, and wakes sleeping workers through the team barrier.

## Dependencies
The implementation relies on ambient macros (`TYPE`, `UTYPE`, `TYPE_is_long`) supplied by the includer, along with helpers from `task.c` such as `gomp_init_task`, `gomp_end_task`, `gomp_clear_parent`, and taskgroup aliases. It also depends on libgomp barrier, mutex, queue, and cancellation helpers.

## Integration Points
This file bridges compiler-lowered `taskloop` directives to the generic task runtime in `task.c`. The cancel path and taskgroup reduction registration make it directly relevant to `cancel-taskgroup-4.c` and to any tests that combine `taskloop` with reductions or explicit taskgroup semantics.

## Risks
Chunking arithmetic is easy to get wrong around negative steps, overflow, strict grainsize semantics, and the transition point between the first and later chunk sizes. The deferred path also depends on correct lifetime and alignment handling for copied arguments and on precise wake-up counts for worker threads.

## Test / Build Signals
The leading comment documents that the source is textually included twice rather than compiled once. In this subset, `cancel-taskgroup-4.c` is the clearest behavioral signal because it drives `master taskloop` plus taskgroup cancellation through this implementation.
