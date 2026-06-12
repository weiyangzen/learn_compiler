# Research: sources/linux/arch/mips/kernel/spinlock_test.c

## Purpose
- Provides lightweight debugfs microbenchmarks for raw spinlock behavior on MIPS.
- Measures a single-threaded uncontended loop and a two-thread contended loop.

## Important APIs/Data Structures
- `ss_get()` measures one million lock/unlock cycles on a local raw spinlock.
- `struct spin_multi_state` and `struct spin_multi_per_thread` coordinate the two-thread test.
- `multi_other()` is the worker loop used both by the current thread and a spawned kthread.
- `spinlock_test()` creates `spin_single` and `spin_multi` debugfs files.

## Control Flow
- Reading `spin_single` runs `ss_get()` and returns elapsed microseconds.
- Reading `spin_multi` creates a helper kthread, synchronizes entry/start/exit with atomics, and reports the elapsed time for the contended loop.
- `device_initcall(spinlock_test)` registers the debugfs endpoints during boot.

## Dependencies
- Depends on debugfs, kthread, hrtimer/ktime timing APIs, raw spinlocks, and `mips_debugfs_dir`.

## Integration Points
- Integrates only through debugfs and initcall registration; it does not affect core locking behavior.
- Uses exported raw spinlock primitives as a diagnostic consumer.

## Risks
- The contended benchmark busy-spins on atomics and can consume CPU aggressively.
- `debugfs_create_file_unsafe()` makes these interfaces debugging-oriented rather than hardened production interfaces.

## Test/Build Signals
- `device_initcall(spinlock_test)` is the build/runtime registration signal.
- Successful creation and readable timing output from `spin_single` and `spin_multi` are the main runtime validation points.
