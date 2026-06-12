# Research: sources/linux/include/linux/rwsem.h

## Purpose
This header defines the public read/write semaphore interface for sleeping reader/writer synchronization, including regular and PREEMPT_RT layouts, assertions, lock guards, nested locking, and non-owner read APIs.

## Important APIs/Data Structures
`struct rw_semaphore` has a non-RT layout with atomic count/owner, optional optimistic spin queue, wait lock, first waiter, debug magic, and lockdep map. Under PREEMPT_RT it wraps `struct rwbase_rt`. APIs include `init_rwsem()`, `DECLARE_RWSEM`, `rwsem_is_locked()`, `rwsem_is_contended()`, `rwsem_assert_held()`, `down_read()`, `down_read_interruptible()`, `down_read_killable()`, `down_read_trylock()`, `down_write()`, `down_write_killable()`, `down_write_trylock()`, `up_read()`, `up_write()`, `downgrade_write()`, nested variants, and lock-guard helpers.

## Control Flow
Readers and writers acquire through `down_*` calls and release through `up_*`. Writers can downgrade to readers. Optional optimistic spinning accelerates non-RT writer acquisition when the owner is running. Lock guard macros create scope-based acquisition/release wrappers. Debug lock allocation adds nested class-aware variants.

## Dependencies
The header depends on linkage, list, spinlock, atomic, err, cleanup/guard helpers, optional `osq_lock`, lockdep, debug rwsem config, hung-task blocker support, and `rwbase_rt` on PREEMPT_RT.

## Integration Points
Rwsems are used throughout MM, VFS, driver, and subsystem code for sleepable read-mostly locks. `rmap.h` uses `struct rw_semaphore` in `anon_vma`, and RT builds share the same `rwbase_rt` base as RT rwlocks.

## Risks
Rwsems can sleep and must not be used where raw spinlocks are required. Non-owner read APIs are explicitly discouraged except for special handoff cases. Layout and semantics differ on PREEMPT_RT; owner/count introspection must use provided helpers. Nested locking APIs only express lock ordering to lockdep and do not permit recursion.

## Test/Build Signals
Build with `CONFIG_PREEMPT_RT`, `CONFIG_RWSEM_SPIN_ON_OWNER`, `CONFIG_DEBUG_RWSEMS`, `CONFIG_DEBUG_LOCK_ALLOC`, and hung-task blocker detection. Runtime tests should include concurrent readers, writer exclusion, trylock failure paths, interruptible/killable acquisition, downgrade, nested lockdep classes, and guard cleanup behavior.
