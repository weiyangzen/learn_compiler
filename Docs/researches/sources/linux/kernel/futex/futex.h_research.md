# Research: sources/linux/kernel/futex/futex.h

## Purpose
`futex.h` is the internal contract for the split futex subsystem. It defines normalized futex flags, queue and PI state structures, lock helper classes, waiter-count ordering helpers, user-memory atomic wrappers, and cross-file function declarations for core, syscall, PI, requeue, and wait/wake code.

## Important APIs/Data Structures
- Internal flags include size bits, `FLAGS_SHARED`, `FLAGS_CLOCKRT`, `FLAGS_HAS_TIMEOUT`, `FLAGS_NUMA`, `FLAGS_STRICT`, and `FLAGS_MPOL`.
- Conversion and validation helpers are `futex_to_flags()`, `futex2_to_flags()`, `futex_size()`, `futex_flags_valid()`, and `futex_validate_input()`.
- `struct futex_hash_bucket` contains `waiters`, `lock`, `chain`, and optional private-hash owner.
- `struct futex_pi_state` contains owned-state list linkage, an `rt_mutex_base`, owner task, refcount, and futex key.
- `struct futex_q` is the per-waiter queue node with plist linkage, task pointer, hash lock pointer, wake callback, key, optional PI state, rt waiter, requeue target key, bitset, requeue state, and hash-ref bookkeeping.
- `struct futex_vector` couples futex2 wait-vector userspace data with kernel queue state.

## Control Flow
The header has no standalone runtime flow, but it shapes every futex path. Syscall code converts UAPI flags into internal flags and validates values. Wait paths initialize `struct futex_q` from `futex_q_init`, derive a key, lock a hash bucket with `futex_q_lock()`, enqueue, sleep, and later unqueue. Wake paths use `futex_match()`, `futex_hb_waiters_pending()`, and wake callbacks. PI and requeue paths use declared helpers for PI-state allocation, owner fixup, double-bucket locking, and requeue wait coordination.

## Dependencies
The header depends on futex UAPI definitions, rtmutex types, scheduler wake queues, compat support, user access helpers, cleanup guard macros, architecture futex atomics, and optional PREEMPT_RT `rcuwait`.

## Integration Points
- All futex C files include this header and rely on its declarations for cross-file calls.
- Architecture code supplies `futex_atomic_cmpxchg_inatomic()` and `arch_futex_atomic_op_inuser()` through `<asm/futex.h>`.
- Lock checking is integrated through annotations on helpers and `DEFINE_CLASS()` guard classes for hash-bucket and private-hash references.

## Risks
- Internal flag conversion must remain consistent with both legacy futex and futex2 UAPI semantics; accepting unsupported sizes or node encodings would corrupt key interpretation.
- `struct futex_q` lifetime is subtle because waiters can free stack-allocated queue nodes once `lock_ptr` is cleared by a waker.
- `double_lock_hb()` ordering by bucket address is relied on to avoid ABBA deadlocks.
- Waiter count helpers encode memory-barrier semantics central to lost-wakeup avoidance.

## Test/Build Signals
- Sparse/context-analysis builds should validate the acquire/release annotations.
- Compile coverage across `CONFIG_64BIT`, compat syscall, `CONFIG_PREEMPT_RT`, `CONFIG_FUTEX_PRIVATE_HASH`, and futex2 syscall paths helps catch struct and helper drift.
