# Research: sources/linux/kernel/futex/waitwake.c

## Purpose
`waitwake.c` implements non-PI futex wait and wake operations, futex wake-op, wait-vector setup and sleeping for futex2 `waitv`, timeout/restart handling for waits, and the memory-ordering protocol that prevents lost wakeups.

## Important APIs/Data Structures
- Public functions include `__futex_wake_mark()`, `futex_wake_mark()`, `futex_wake()`, `futex_wake_op()`, `futex_do_wait()`, `futex_unqueue_multiple()`, `futex_wait_multiple_setup()`, `futex_wait_multiple()`, `futex_wait_setup()`, `__futex_wait()`, and `futex_wait()`.
- `struct futex_q` is the queued waiter; wake callbacks add tasks to `wake_q_head` for deferred wakeup after bucket locks are dropped.
- `struct futex_vector` provides futex2 multi-wait state.
- Restart handling uses `current->restart_block` and `futex_wait_restart()`.

## Control Flow
The file's leading comment defines the core ordering: waiters increment a bucket waiter count before reading the user futex under the bucket lock, and wakers read the waiter count with a full barrier before deciding whether to take the lock. This ensures a waiter either sees the user value change or is visible to the waker.

`futex_wait_setup()` derives the key, locks the bucket with waiter accounting, reads the user futex with page faults disabled, compares it to the expected value, sets the current task state to interruptible/freezable, and queues the waiter. `__futex_wait()` then calls `futex_do_wait()`, unqueues after wake/signal/timeout, retries spurious wakeups, and returns timeout or restart errors. `futex_wait()` adds hrtimer setup and restart-block installation.

`futex_wake()` derives the key, skips locking if waiter count says none are pending, scans matching waiters by bitset, rejects PI waiters on non-PI wake, marks them woken, drops the lock, and calls `wake_up_q()`. `futex_wake_op()` additionally performs an encoded atomic operation on a second futex address and conditionally wakes waiters from both buckets. Multi-wait setup first derives all keys, then queues each futex after setting task state, with cleanup if any futex is already woken or mismatched.

## Dependencies
This file depends on futex core key/hash/queue helpers, architecture atomic futex operations, scheduler sleep/wake APIs, signal handling, freezer task states, hrtimers, priority lists, and user access helpers.

## Integration Points
- Legacy and futex2 syscalls in `syscalls.c` call the wait, wake, waitv, and wake-op functions here.
- `requeue.c` uses `futex_wait_setup()` and `futex_do_wait()` for `FUTEX_WAIT_REQUEUE_PI`.
- `core.c` robust-list cleanup calls `futex_wake()` when an exiting owner marks a robust futex owner-dead.
- `futex.h` provides waiter count helpers whose barriers are explained and exercised here.

## Risks
- The lost-wakeup prevention protocol depends on exact waiter-count barriers and lock ordering; weakening it can leave waiters asleep forever.
- Waiters use stack-allocated `struct futex_q`; wakers must not touch a queue node after publishing `q->lock_ptr = NULL`.
- `futex_wake_op()` must handle user faults without holding bucket locks and must retry correctly for private versus shared mappings.
- Multi-wait setup can sleep during key derivation, so it separates key fetching from queue insertion to avoid missed wake events.
- Non-PI wake paths must reject PI queue entries to avoid corrupting rtmutex-backed state.

## Test/Build Signals
- Runtime signals include wait/wake bitset behavior, timeout, signal restart, spurious wake retry, wake-op arithmetic/compare operations, futex2 waitv with multiple addresses, freezer interaction, and fault retry behavior.
- Build signals include architecture futex atomic support, freezer-enabled task states, and syscall restart support.
