# Research: sources/linux/kernel/sched/wait_bit.c

## Purpose

This file implements hashed wait queues for waiting on individual bits or variable addresses. It supports APIs behind `wait_on_bit()`, `wait_on_bit_lock()`, `wait_var_event()`, and matching wakeups, allowing many unrelated wait addresses to share a compact wait queue table.

## Important APIs and Data Structures

- `WAIT_TABLE_BITS` and `WAIT_TABLE_SIZE` define a 256-entry hashed table of `wait_queue_head_t` objects.
- `bit_wait_table` is the global cacheline-aligned wait queue pool.
- `struct wait_bit_key` identifies a waited bit through `flags` and `bit_nr`, with optional timeout.
- `struct wait_bit_queue_entry` wraps a wait queue entry plus its `wait_bit_key`.
- Public APIs include `bit_waitqueue()`, `wake_bit_function()`, `__wait_on_bit()`, `out_of_line_wait_on_bit()`, `out_of_line_wait_on_bit_timeout()`, `__wait_on_bit_lock()`, `out_of_line_wait_on_bit_lock()`, `__wake_up_bit()`, `wake_up_bit()`, `__var_waitqueue()`, `init_wait_var_entry()`, `wake_up_var()`, `bit_wait()`, `bit_wait_io()`, `bit_wait_timeout()`, and `wait_bit_init()`.

## Control Flow

`bit_waitqueue()` hashes the target word address and bit number into `bit_wait_table`. Waiters are initialized with `DEFINE_WAIT_BIT()` or `init_wait_var_entry()`, then passed into the generic wait queue helpers from `wait.c`.

`__wait_on_bit()` loops by preparing a non-exclusive wait, invoking the supplied action while the bit remains set, and exiting once `test_bit_acquire()` observes the bit clear or the action returns an error. `out_of_line_wait_on_bit()` and its timeout variant construct the hashed wait queue and wait entry for callers that cannot use inlined helpers.

`__wait_on_bit_lock()` uses exclusive waiting and tries to acquire the bit with `test_and_set_bit()`. It sleeps through the caller-provided action while the bit is already set. When `test_and_set_bit()` succeeds in observing the bit as clear and setting it, the caller owns the bit lock and the function returns 0.

Wakeup uses `wake_up_bit()` or `__wake_up_bit()`. A `wait_bit_key` is passed as the wake key to `__wake_up()`, and `wake_bit_function()` filters out waiters for other words or bits and refuses to wake if the bit is still set. Variable waits reuse the same table with `bit_nr = -1`; `var_wake_function()` matches only on the variable address.

## Dependencies

The file includes `<linux/sched/debug.h>` and local `sched.h`. It depends on the generic wait queue implementation, bit operations (`test_bit`, `test_bit_acquire`, `test_and_set_bit`), hashing helpers (`hash_long`, `hash_ptr`), scheduler sleeps (`schedule`, `io_schedule`, `schedule_timeout`), jiffies/time comparison helpers, and signal state checks.

## Integration Points

This file is the bridge between address/bit based waiting APIs and the generic wait queue engine. Filesystems, memory management, page flags, lock bits, and variable-condition waiters can sleep without allocating one wait queue per bit. `wake_up_bit()` integrates with callers that clear bits and then publish the wakeup; `wake_up_var()` integrates with `wait_var_event()`-style condition waits.

## Risks

The strongest risk is memory ordering. The file documents that callers must issue a full memory barrier after clearing a bit or updating the variable condition before wakeup, unless the clearing operation is already fully ordered. Without that ordering, a waiter may observe stale protected state after waking. Hash collisions are intentional, so wake functions must keep exact key checks correct. Timeout handling depends on storing `jiffies + timeout` before sleeping. The lock-bit path must keep `finish_wait()` ordering paired with `test_and_set_bit()` to avoid queue leaks or missed wakeups.

## Test and Build Signals

Build coverage comes from users of bit waits across core kernel code. Runtime signals include stress tests for page/bit lock contention, timeout behavior returning `-EAGAIN`, interruptible waits returning `-EINTR`, and lockdep or scheduler warnings around invalid sleep contexts. A useful directed test would force hash collisions between unrelated addresses and verify that only matching waiters wake.
