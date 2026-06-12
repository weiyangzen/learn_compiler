# Research: sources/linux/io_uring/poll.h

## Purpose
Defines shared poll state and declares the explicit and internal poll APIs used by io_uring request execution.

## Important APIs/Data Structures
`IO_POLL_ALLOC_CACHE_MAX` sizes poll allocation caching. `enum { IO_APOLL_OK, IO_APOLL_ABORTED, IO_APOLL_READY }` reports internal async-poll arming results. `struct io_poll` holds the target file, wait-queue head, event mask, retry count, and wait entry. `struct async_poll` supports an optional second wait queue. `io_poll_multishot_retry` increments `poll_refs` for owned multishot retries.

## Control Flow
Operation dispatch calls `io_poll_add_prep`/`io_poll_add` and `io_poll_remove_prep`/`io_poll_remove`. Other operations arm internal poll through `io_arm_poll_handler` or `io_arm_apoll`. Wakeups eventually call `io_poll_task_func` as task_work.

## Dependencies
Includes `linux/io_uring_types.h` for request, context, and task types. It depends conceptually on wait queues and poll masks used in `poll.c`.

## Integration Points
Read/write, command, timeout/cancel, NAPI, and task_work code depend on these declarations. The multishot retry helper is used by multishot read paths to keep poll armed after a CQE.

## Risks
The `io_poll` layout is embedded inside request command storage and async allocation paths, so field changes affect memory sizing and cleanup. Misusing `io_poll_multishot_retry` outside owned contexts can corrupt `poll_refs`.

## Test/Build Signals
Build errors will show if operation dispatch or rw integration loses prototypes. Runtime signals are successful async-poll retries, explicit poll requests, and clean cancellation under teardown.
