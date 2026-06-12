# Research: sources/linux/include/linux/srcu.h

## Purpose
This header provides the public Sleepable RCU API. It defines initialization, read-side locking flavors, grace-period waiting and polling, callback queuing, cleanup, dereference helpers, lockdep annotations, and cleanup guards.

## Important APIs/Data Structures
Important APIs include `init_srcu_struct*()`, `cleanup_srcu_struct()`, `srcu_read_lock()`, `srcu_read_unlock()`, `srcu_read_lock_fast()`, `srcu_read_unlock_fast()`, `srcu_read_lock_nmisafe()`, `srcu_down_read()`, `srcu_up_read()`, `synchronize_srcu()`, `synchronize_srcu_expedited()`, `call_srcu()`, `srcu_barrier()`, polling helpers, `srcu_dereference*()`, and SRCU lock guards. It uses `struct srcu_struct` from either `srcutiny.h` or `srcutree.h`.

## Control Flow
The header selects Tiny SRCU or Tree SRCU by configuration, then layers common public wrappers over implementation-specific `__srcu_*()` primitives. Each read flavor checks that the `srcu_struct` was initialized for that flavor, acquires lockdep state when appropriate, and returns either a small index or a per-CPU counter pointer that must be passed back unchanged to the matching unlock.

## Dependencies
It depends on mutexes, RCU update APIs, workqueues, segmented callback lists, lockdep, and the selected SRCU implementation header.

## Integration Points
SRCU is used by subsystems that need RCU-style read-side protection while allowing readers to sleep. The header integrates with lockdep/prove-RCU, callback infrastructure, grace-period polling, NMI-safe readers, tracing-safe notrace readers, and cleanup guard macros.

## Risks
Risks include mixing incompatible read flavors on one `srcu_struct`, waiting for an SRCU grace period while inside that same SRCU read-side critical section, passing the wrong cookie to unlock, using fast readers when RCU is not watching, and confusing semaphore-like `srcu_down_read()` semantics with same-context `srcu_read_lock()` semantics.

## Test/Build Signals
Build signals include `CONFIG_TINY_SRCU`, `CONFIG_TREE_SRCU`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PROVE_RCU`, and `CONFIG_NEED_SRCU_NMI_SAFE`. Runtime signals include rcutorture SRCU tests, lockdep/prove-RCU splats, callback draining through `srcu_barrier()`, expedited grace-period tests, and polling-cookie correctness.
