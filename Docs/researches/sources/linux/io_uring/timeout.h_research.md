# Research: sources/linux/io_uring/timeout.h

## Purpose
Declares timeout request data and timeout lifecycle APIs used by dispatch, completion, cancellation, and linked-request handling.

## Important APIs/Data Structures
`struct io_timeout_data` stores request pointer, `hrtimer`, parsed time, hrtimer mode, and timeout flags. Declared APIs cover flushing, canceling, killing, queueing linked timeouts, disarming next linked timeout, prep/issue of timeout and link-timeout, and timeout remove/update.

## Control Flow
Timeout prep allocates and initializes `io_timeout_data`; issue starts timers; completion paths disarm linked timeouts; cancel/teardown paths remove or kill active timers.

## Dependencies
Relies on hrtimer types and core io_uring request/context types. Forward-declares `struct io_cancel_data`.

## Integration Points
Used by timeout implementation, central completion/link handling, and cancellation code.

## Risks
The request pointer in `io_timeout_data` is used from timer callbacks, so lifetime and ref handling must match implementation assumptions. Header changes affect both normal and linked timeouts.

## Test/Build Signals
Build confirms timeout APIs match users. Runtime signals are successful timeout completion, linked timeout disarm, and timeout cancellation.
