# Research: sources/linux/kernel/futex/pi.c

## Purpose
`pi.c` implements priority-inheritance futex lock and unlock slow paths. It connects user-space futex words to kernel `rt_mutex` state, manages `struct futex_pi_state` lifetime and ownership, detects inconsistent user/kernel state, handles owner death and owner exit races, and fixes up user-space owner TIDs after rtmutex acquisition or lock stealing.

## Important APIs/Data Structures
- Public functions are `refill_pi_state_cache()`, `get_pi_state()`, `put_pi_state()`, `futex_lock_pi_atomic()`, `fixup_pi_owner()`, `futex_lock_pi()`, and `futex_unlock_pi()`.
- `struct futex_pi_state` links an rtmutex, owner task, futex key, refcount, and the owner's `pi_state_list`.
- `current->pi_state_cache` stores one preallocated PI state to avoid allocation under hash-bucket locks.
- Locking order is documented as `hb->lock` then `pi_mutex->wait_lock` then `p->pi_lock`.
- `struct rt_mutex_waiter` is embedded on the waiting task stack for proxy lock operations.

## Control Flow
`futex_lock_pi()` preallocates PI state, sets up an optional timeout, derives a writable futex key, locks the hash bucket, and calls `futex_lock_pi_atomic()`. The atomic helper reads the user word, rejects self-deadlock, attaches to existing top-waiter PI state if present, atomically takes an unowned futex if possible, or sets `FUTEX_WAITERS` and attaches new PI state to the owner task. If acquisition is not immediate, `futex_lock_pi()` queues the futex waiter, starts an rtmutex proxy lock, sleeps if necessary, then uses `fixup_pi_owner()` to reconcile kernel and user-space owner state before unqueueing.

`futex_unlock_pi()` verifies the current task owns the user-space futex, locks the bucket, and checks for a top waiter. If a valid PI waiter exists, it locks the PI mutex wait lock, gets the top rtmutex waiter, and `wake_futex_pi()` transfers the user-space TID and rtmutex ownership to the next owner. If no kernel waiter exists, it atomically clears the futex word. Fault and `-EAGAIN` cases retry after faulting in the page or rescheduling.

## Dependencies
This file depends on `futex.h` core queue/key helpers, rtmutex internals from `../locking/rtmutex_common.h`, task lookup and task PI locks, scheduler RT support, user atomic futex operations, robust-exit state from `core.c`, and fault-in helpers.

## Integration Points
- Legacy syscall dispatch in `syscalls.c` calls `futex_lock_pi()` and `futex_unlock_pi()`.
- Requeue-PI code in `requeue.c` calls `futex_lock_pi_atomic()` and relies on `fixup_pi_owner()`.
- Exit cleanup in `core.c` drops PI state and wakes rtmutex waiters through `put_pi_state()` and `exit_pi_state_list()`.
- `fork.c` initializes task PI fields through `rt_mutex_init_task()` and `futex_init_task()`.

## Risks
- User-space futex words can be malicious or stale; PI code must reject mismatches between futex TID, `pi_state->owner`, and rtmutex owner.
- Faults while updating the futex word require dropping locks and revalidating PI state; doing state changes in the wrong order can leave irreconcilable owner mismatches.
- Owner exit races can livelock unless waiters block on `futex_exit_mutex` through `wait_for_owner_exiting()`.
- Unlock must handle waiters that are concurrently leaving and may have futex queue state but no rtmutex waiter.
- PI paths are disabled by configuration; callers must preserve `-ENOSYS` behavior when `CONFIG_FUTEX_PI` is off.

## Test/Build Signals
- Build coverage should include `CONFIG_FUTEX_PI` enabled and disabled, PREEMPT_RT-sensitive locking, and fault-injection builds.
- Runtime signals include PI mutex lock/unlock, trylock, timeout, signal interruption, owner death, owner exiting during lock acquisition, lock stealing, and invalid-user-word tests.
