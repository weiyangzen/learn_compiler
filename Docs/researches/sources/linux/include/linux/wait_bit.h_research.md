# Research: sources/linux/include/linux/wait_bit.h

## Purpose
This header defines wait helpers for sleeping on individual bits or arbitrary variable addresses. It builds on wait queues but hashes waits through shared queues keyed by a word/bit or variable address.

## Important APIs/data structures
- `struct wait_bit_key` identifies a bit wait by flags pointer, bit number, and optional timeout.
- `struct wait_bit_queue_entry` combines a bit key with a wait queue entry.
- APIs include `bit_waitqueue()`, `wake_up_bit()`, `__wake_up_bit()`, `__wait_on_bit*()`, `out_of_line_wait_on_bit*()`, `wait_bit_init()`, and `wake_bit_function()`.
- Inline wait APIs include `wait_on_bit()`, `wait_on_bit_io()`, timeout/action variants, and lock variants that atomically set the bit before returning.
- Variable wait APIs include `wait_var_event*()`, `wake_up_var()`, `wake_up_var_locked()`, and protected/locked variants.
- Release/acquire helpers include `clear_and_wake_up_bit()`, `test_and_clear_wake_up_bit()`, `atomic_dec_and_wake_up()`, and `store_release_wake_up()`.

## Control flow
Bit waiters first test the bit with acquire semantics; if it is set, they enqueue on a hashed waitqueue and sleep through a configurable action. Wakers clear or update the bit/variable with release ordering and call the corresponding wake helper. Lock variants wait until the bit clears and then set it atomically before returning.

## Dependencies
The header depends on `linux/wait.h`, atomic bit operations, scheduler states, IO scheduling, lockdep, memory barriers, and atomic counters.

## Integration points
Filesystems, page flags, buffer state, writeback, block I/O, and other kernel subsystems use bit waits for compact synchronization without embedding a waitqueue per object. Variable wait helpers integrate with lock-protected state machines.

## Risks
The waker must use the matching wake helper after clearing or changing the waited state; otherwise waiters can sleep indefinitely. Memory ordering is central: `clear_and_wake_up_bit()` and `store_release_wake_up()` encode release semantics expected by waiters. Variable waits under locks require `wake_up_var_locked()` or equivalent protection to avoid races.

## Test/build signals
Build with lockdep and SMP enabled. Runtime signals include no missed wakeups for page/buffer bit waits, correct timeout/signal returns, lock variants acquiring bits exactly once, and memory-order-sensitive tests observing writes made before wakeup.
