# Research: sources/linux/lib/once.c

## Purpose
`once.c` implements support routines for `DO_ONCE()` and `DO_ONCE_SLEEPABLE()` style macros, ensuring one-time execution and disabling static-branch overhead after completion.

## Important APIs/Data Structures
- `struct once_work` carries a work item, static key, and module reference for deferred branch disabling.
- `once_lock` protects atomic-context one-time state.
- `once_mutex` protects sleepable one-time state.
- Public exports are `__do_once_start()`, `__do_once_done()`, `__do_once_sleepable_start()`, and `__do_once_sleepable_done()`.

## Control Flow
The start helpers acquire the relevant lock and return false if the `done` flag is already set, balancing sparse annotations before early return. The done helpers set `done`, release the lock, and disable the static branch. Non-sleepable completion schedules work so static key manipulation can run later with a module reference held; sleepable completion disables directly.

## Dependencies
The file depends on spinlocks, mutexes, workqueues, static keys, slab allocation, and module reference helpers.

## Integration Points
The public macros in `linux/once.h` call these helpers around caller-supplied one-time code. Modules pass their owner so deferred work does not run after module unload.

## Risks
If allocation of `once_work` fails, the static branch remains enabled even though the operation is marked done, preserving correctness but losing the fast disabled path. The done helper must be paired with a true start return; otherwise locking annotations and runtime locking break.

## Test/Build Signals
Build coverage should include both sleepable and non-sleepable macro users. Runtime tests should verify exactly-once execution under concurrency, module reference retention for deferred work, and correct early-return behavior after `done` is set.

