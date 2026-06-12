# Research: sources/linux/lib/test_context-analysis.c

## Purpose
- Provides compile-only coverage for Clang context analysis annotations used by kernel locking helpers. It exercises guarded fields, pointer guards, RCU/SRCU annotations, lock assertions, scoped guards, conditional guards, local locks, bit locks, ww mutexes, and per-cpu lock access patterns that should not produce false positives.

## Important APIs/Data Structures
- `context_unsafe()`, `__guarded_by`, `__pt_guarded_by`, `__rcu_guarded`, `__must_hold_shared`, and `__bitlock()` are the annotation surface under test.
- `TEST_SPINLOCK_COMMON()` generates repeated cases for raw spinlocks, regular spinlocks, write locks, and read locks.
- Representative structures include `test_mutex_data`, `test_seqlock_data`, `test_rwsem_data`, `test_rcu_data`, `test_srcu_data`, `test_local_lock_data`, `test_local_trylock_data`, and `test_ww_mutex_data`.
- The code uses guard macros such as `guard(mutex)`, `guard(rwsem_read)`, `guard(rcu)`, `scoped_cond_guard()`, and `scoped_seqlock_read()`.

## Control Flow
- There is no module init path or runtime selftest; all functions are `__used` compile targets for static context analysis.
- Each helper models a lock acquisition, guarded field access, assertion, unlock sequence, or RCU dereference so the analyzer can prove the context is held.
- Trylock and conditional guard functions validate that guarded accesses are accepted only in the branch or scope where acquisition succeeded.
- RCU/SRCU cases separate reader, updater, assertion, reentrant lock, and guard forms to cover shared context propagation.

## Dependencies
- Depends on kernel lock headers: bit spinlocks, local locks, mutexes, percpu accessors, RCU, rwsems, seqlocks, spinlocks, SRCU, and ww mutexes.
- Depends on compiler support for the kernel context-analysis attributes; the file is useful mainly in Clang builds with that analysis enabled.

## Integration Points
- Lives in `lib/` as a build-only regression suite for annotation changes in common synchronization APIs.
- Integration is at compile time through normal kernel build coverage; analyzer warnings are the observable output.
- The file provides examples for maintainers adding new guard annotations to core locking primitives.

## Risks
- The tests are designed to avoid false positives, so they do not prove that missing warnings are caught for every unsafe pattern.
- Generated macro cases can hide coverage gaps when a lock API has special semantics not represented by `TEST_SPINLOCK_COMMON()`.
- The bit spinlock note documents known precision limits around recognizing the exact protected bit.

## Test/Build Signals
- Expected signal is clean compilation without context-analysis warnings for all modeled safe patterns.
- Any new analyzer warning in this file is a regression candidate in the annotations or in the compiler analysis.
- There is no runtime pass/fail output because the file has no initcall or exported test entry point.
