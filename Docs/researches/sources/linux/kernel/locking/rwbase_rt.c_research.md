# Research: sources/linux/kernel/locking/rwbase_rt.c

## Purpose
Provides shared PREEMPT_RT reader/writer lock base logic used by RT rwsems and RT rwlocks. It combines an atomic reader counter with an underlying rtmutex for writers and slow readers.

## Important APIs/Data Structures
- Operates on `struct rwbase_rt`, which contains `atomic_t readers` and an `rt_mutex_base`.
- Core helpers include `rwbase_read_trylock()`, `rwbase_read_lock()`, `rwbase_read_unlock()`, `rwbase_write_lock()`, `rwbase_write_trylock()`, `rwbase_write_unlock()`, and `rwbase_write_downgrade()`.
- Uses `READER_BIAS` and `WRITER_BIAS` constants from public RT rwbase definitions.
- Requires including files to define scheduler/rtmutex adapter macros such as `rwbase_rtmutex_lock_state()` and `rwbase_schedule()`.

## Control Flow
- Readers fast-acquire by incrementing `readers` while it is negative, meaning reader bias is present and no writer is excluding new readers.
- Reader slow path takes the underlying rtmutex, increments the reader count if successful, drops the rtmutex, and returns.
- Reader unlock decrements `readers`; if it reaches zero, a waiting writer owner is woken.
- Writer lock first takes the rtmutex, subtracts `READER_BIAS` to force new readers slow, then waits until active readers drain and marks `WRITER_BIAS`.
- Writer unlock clears writer state, restores reader bias with release semantics, and unlocks the rtmutex.
- Downgrade releases writer ownership while accounting current as one reader.

## Dependencies
- Depends on rtmutex core helpers supplied by the includer, raw spinlocking around the rtmutex wait lock, wake queues, scheduler state helpers, and lock tracepoints.
- Included by `rwsem.c` for RT rwsems and by `spinlock_rt.c` for RT rwlocks.

## Integration Points
- `rwsem.c` maps public rwsem APIs onto this base under `CONFIG_PREEMPT_RT`.
- `spinlock_rt.c` maps `rwlock_t` APIs onto this base for RT.
- Lockdep and scheduling behavior are controlled by the includer's wrappers so rwsems can be interruptible while rwlocks use state-preserving RT lock waits.

## Risks
- The file is include-based common code; adapter macros must be defined correctly before inclusion.
- RT reader/writer primitives are not writer-fair by design; continuous readers can starve writers in pathological workloads.
- Reader fast paths rely on acquire/release atomic ordering because they do not take an inner lock.
- Waking the writer owner can race with fast-path release and may be spurious by design.

## Test/Build Signals
- Build PREEMPT_RT rwsem and rwlock configurations.
- Run rwsem/rwlock contention and RT latency tests, including signal-interruptible rwsem write/read paths.
- Lock contention tracepoints with `LCB_F_RT`, lockdep, and scheduler latency measurements are key signals.
