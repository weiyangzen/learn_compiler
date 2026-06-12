# Research: sources/linux/include/linux/seqlock.h

## Purpose
This header implements the public sequence counter and seqlock APIs for lockless readers with serialized writers. It provides plain `seqcount_t`, lock-associated sequence counters, latch sequence counters, full `seqlock_t`, read/retry helpers, writer helpers, and scoped cleanup-based guards.

## Important APIs/Data Structures
Important APIs include `seqcount_init()`, `read_seqcount_begin()`, `read_seqcount_retry()`, `raw_read_seqcount_begin()`, `write_seqcount_begin()`, `write_seqcount_end()`, `write_seqcount_invalidate()`, `seqcount_latch_init()`, `seqlock_init()`, `DEFINE_SEQLOCK()`, `read_seqbegin()`, `read_seqretry()`, `write_seqlock()`, `write_sequnlock()`, IRQ/BH variants, exclusive read-lock variants, and conditional lockless-or-locking helpers such as `read_seqbegin_or_lock()`. Static initializers include `SEQCNT_ZERO()` and `__SEQLOCK_UNLOCKED()`.

## Control Flow
Lockless readers sample a sequence value, copy protected data, then retry if the sequence changed or was odd. Writers enter a serialized write section, increment the sequence to odd, update data, then increment to even. `seqlock_t` adds an internal spinlock for writer serialization, while associated `seqcount_LOCKNAME_t` types let lockdep verify external writer locks. Latch counters allow readers to switch between two copies while writers update the inactive copy.

## Dependencies
The header depends on compiler helpers, cleanup guards, KCSAN checks, lockdep, mutexes, preemption helpers, `seqlock_types.h`, spinlocks, and architecture processor helpers. Behavior changes under `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PREEMPT_RT`, and KCSAN-related instrumentation.

## Integration Points
It integrates with timekeeping, VDSO-style readers, networking stats, scheduler/accounting data, and other hot paths where readers must avoid taking locks while writers remain serialized.

## Risks
Protected data must not include pointers whose lifetime can disappear while a lockless reader is copying. Writers must be serialized and non-preemptible as required by the chosen seqcount type. Readers must retry correctly and avoid side effects inside retry loops. PREEMPT_RT and associated-lock semantics make choosing the right variant important.

## Test/Build Signals
Build signals include lockdep, KCSAN, PREEMPT_RT, and cleanup-guard configurations. Runtime signals include no lockdep writer-serialization warnings, no KCSAN reports for intended seqlock regions, and stress tests showing readers eventually observe consistent snapshots.
