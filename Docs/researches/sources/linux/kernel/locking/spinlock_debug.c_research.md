# Research: sources/linux/kernel/locking/spinlock_debug.c

## Purpose
Implements DEBUG_SPINLOCK initialization and runtime checks for raw spinlocks and, on non-RT builds, raw rwlocks.

## Important APIs/Data Structures
- Exports `__raw_spin_lock_init()` and non-RT `__rwlock_init()`.
- Provides `do_raw_spin_lock()`, `do_raw_spin_trylock()`, `do_raw_spin_unlock()`, and non-RT raw read/write lock debug wrappers.
- Debug state uses `magic`, `owner`, and `owner_cpu` fields in lock structures.
- `spin_dump()`, `spin_bug()`, and `rwlock_bug()` emit emergency diagnostics and stack dumps.

## Control Flow
- Initialization validates that the memory is not a freed held lock under lockdep, initializes the lockdep map, resets architecture lock state, and fills debug owner fields.
- Before spin lock acquisition, debug checks validate magic value and detect same-task or same-CPU recursion.
- After successful acquisition, owner CPU and task are recorded.
- Unlock checks magic, locked state, owner task, and owner CPU before clearing ownership and releasing the architecture lock.
- Non-RT rwlock debug code performs similar checks for write lock ownership and magic, while read lock checks are lighter.

## Dependencies
- Depends on public spinlock definitions, NMI/interrupt context helpers, debug locks, delay/export support, PID/task reporting, architecture raw lock operations, and MMIO write-barrier hooks.
- Non-RT rwlock debug code is disabled under PREEMPT_RT.

## Integration Points
- Called by raw spinlock/rwlock API wrappers when debug spinlocks are configured.
- Lockdep maps are initialized for debug-aware locks.
- Diagnostic output feeds kernel logs and stack dumps during lock misuse.

## Risks
- Debug owner tracking must not introduce races that hide real locking bugs; `READ_ONCE()`/`WRITE_ONCE()` are used for diagnostic fields.
- Some checks are intentionally fatal/noisy; false positives can disable debug locks.
- UP trylock failure checks assume no true contention exists on uniprocessor builds.
- PREEMPT_RT uses different rwlock implementations, so non-RT rwlock debug code must remain guarded.

## Test/Build Signals
- Build with `CONFIG_DEBUG_SPINLOCK`, `CONFIG_DEBUG_LOCK_ALLOC`, SMP and UP variants, and non-RT/RT configs.
- Intentionally misusing locks in debug tests should produce bad magic, recursion, wrong owner, or already-unlocked reports.
- Normal lock stress should not emit emergency debug messages.
