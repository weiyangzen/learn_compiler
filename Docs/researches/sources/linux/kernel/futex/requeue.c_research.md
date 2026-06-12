# Research: sources/linux/kernel/futex/requeue.c

## Purpose
`requeue.c` implements futex requeue operations, including plain requeue from one futex wait queue to another and requeue-PI used by condition-variable style waits that move waiters from a non-PI futex to a PI futex. It also defines the shared `futex_q_init` initializer.

## Important APIs/Data Structures
- `futex_q_init` supplies default wake callback, initial key, bitset, and requeue state for stack-allocated waiters.
- Requeue-PI states include `Q_REQUEUE_PI_NONE`, `IGNORE`, `IN_PROGRESS`, `WAIT`, `DONE`, and `LOCKED`.
- Public functions are `futex_requeue()` and `futex_wait_requeue_pi()`.
- Internal helpers include `requeue_futex()`, `futex_requeue_pi_prepare()`, `futex_requeue_pi_complete()`, `futex_requeue_pi_wakeup_sync()`, `requeue_pi_wake_futex()`, `futex_proxy_trylock_atomic()`, and `handle_early_requeue_pi_wakeup()`.

## Control Flow
Plain `futex_requeue()` validates counts, derives source and target keys, locks both buckets with waiter accounting, optionally compares the source futex value, then walks source waiters. It wakes the first `nr_wake` matching waiters and moves up to `nr_requeue` remaining waiters to the target bucket with `requeue_futex()`.

For requeue-PI, `futex_requeue()` requires `nr_wake == 1`, distinct source/target keys, and a preallocated PI state. It first calls `futex_proxy_trylock_atomic()` to let the top waiter acquire the target PI futex immediately when possible or establish PI state. Remaining compatible waiters are prepared with `futex_requeue_pi_prepare()`, queued into the target rtmutex through `rt_mutex_start_proxy_lock()`, then either woken as already locked, moved to the target hash bucket, or rejected on deadlock.

`futex_wait_requeue_pi()` waits on the initial non-PI futex with a stack `rt_mutex_waiter` and a target key. After wakeup it synchronizes with the requeue side using `requeue_state`: early wakeups are handled on the original bucket, locked wakeups may need owner fixup, and completed requeues wait on the target rtmutex before unqueueing PI state.

## Dependencies
This file depends on futex core hash/key/queue helpers, wait setup and sleep helpers from `waitwake.c`, PI helpers from `pi.c`, rtmutex proxy-lock APIs, task signal state, priority lists, and optional PREEMPT_RT `rcuwait` behavior defined in `futex.h`.

## Integration Points
- Legacy `FUTEX_REQUEUE`, `FUTEX_CMP_REQUEUE`, `FUTEX_WAIT_REQUEUE_PI`, and `FUTEX_CMP_REQUEUE_PI` dispatch from `syscalls.c` into this file.
- Futex2 `sys_futex_requeue` also calls `futex_requeue()` after parsing two `struct futex_waitv` entries.
- `waitwake.c` supplies `futex_wait_setup()` and `futex_do_wait()` used by `futex_wait_requeue_pi()`.
- `pi.c` supplies `futex_lock_pi_atomic()` and `fixup_pi_owner()` for requeue-PI target lock handling.

## Risks
- Requeue-PI has intricate races with early timeout/signal wakeups; the atomic `requeue_state` transitions are required to prevent a waiter from blocking on both a hash bucket rtlock and an rtmutex on PREEMPT_RT.
- Requeueing between identical keys or mixing PI and non-PI waiters is invalid and must be rejected to avoid corrupting queue semantics.
- The target bucket waiter count is incremented before double locking and must always be decremented on exits.
- PI-state references are transferred to waiters; missing `put_pi_state()` paths would leak, while premature drops would use-after-free.

## Test/Build Signals
- Build coverage should include `CONFIG_FUTEX_PI` on/off and PREEMPT_RT variants.
- Runtime signals include `FUTEX_CMP_REQUEUE`, futex2 requeue, condition-variable broadcast/signal requeue-PI tests, timeout and signal races during requeue, deadlock detection in proxy lock, and owner-exit retry cases.
