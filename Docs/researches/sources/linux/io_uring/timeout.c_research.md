# Research: sources/linux/io_uring/timeout.c

## Purpose
Implements io_uring timeout requests, linked timeouts, timeout removal/update, multishot timeouts, timeout flushing by completion sequence, and timeout cancellation during task/ring teardown.

## Important APIs/Data Structures
`struct io_timeout` stores sequence offset, target sequence, repeat count, list linkage, and linked-request back pointers. `struct io_timeout_rem` stores remove/update arguments. `struct io_timeout_data` is declared in `timeout.h` and contains the hrtimer, time, mode, flags, and request pointer. Public APIs include `io_timeout_prep`, `io_link_timeout_prep`, `io_timeout`, `io_timeout_remove_prep`, `io_timeout_remove`, `io_timeout_cancel`, `io_flush_timeouts`, `io_queue_linked_timeout`, `io_disarm_next`, and `io_kill_timeouts`.

## Control Flow
Prep validates timeout flags, parses absolute/relative or immediate time, allocates async timer data, and initializes normal or linked timer callbacks. Normal issue inserts the timeout in sequence order or as a no-sequence timeout, then starts the hrtimer. Timer callbacks remove list entries, set `-ETIME`, and queue task_work; multishot completion can post `IORING_CQE_F_MORE` and rearm. Remove/update either cancels by user data or restarts an existing timeout with new time/mode. Linked timeout expiry cancels the linked head and completes the timeout.

## Dependencies
Depends on hrtimers, time namespaces, completion/cancel helpers, request refs, completion locks, timeout locks, and tracepoints.

## Integration Points
Linked request completion calls `io_disarm_next`. Cancellation paths call `io_timeout_cancel` and teardown calls `io_kill_timeouts`. Completion flushing calls `io_flush_timeouts` to satisfy sequence-based timeouts as CQEs advance.

## Risks
Timer/list races are the main risk: `hrtimer_try_to_cancel`, `timeout->head`, linked request refs, and lock ordering between `completion_lock` and `timeout_lock` must remain correct. Multishot timeout rearming must not post CQEs after overflow or cancellation.

## Test/Build Signals
Build validates hrtimer callback signatures and refs helpers. Runtime signals include normal, absolute, boottime/realtime, immediate, sequence, multishot, linked timeout, timeout update/remove, cancellation, and ring teardown tests.
