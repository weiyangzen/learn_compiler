# Research: sources/linux/include/trace/events/io_uring.h

## Purpose
`io_uring.h` defines io_uring tracepoints for ring creation, registration, request submission/defer/linking, async work, polling, completions, failures, overflows, and task/local work.

## Important APIs/data structures
- `TRACE_SYSTEM` is `io_uring`.
- Trace events: `io_uring_create`, `io_uring_register`, `io_uring_file_get`, `io_uring_queue_async_work`, `io_uring_defer`, `io_uring_link`, `io_uring_cqring_wait`, `io_uring_fail_link`, `io_uring_complete`, `io_uring_submit_req`, `io_uring_poll_arm`, `io_uring_task_add`, `io_uring_req_failed`, `io_uring_cqe_overflow`, `io_uring_task_work_run`, `io_uring_short_write`, `io_uring_local_work_run`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events capture ring context, file descriptors, opcodes, user data, request pointers, flags, CQE data, task work counters, poll masks, and failure location fields.

## Control flow
io_uring emits lifecycle events at setup/register, traces request movement through submit/defer/link/async/poll, records completion or failure, and tracks task/local work execution.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `uapi/linux/io_uring.h`, `linux/io_uring_types.h`, `linux/io_uring.h`, `trace/define_trace.h`
- Includes `uapi/linux/io_uring.h`, `linux/io_uring_types.h`, `linux/io_uring.h`, and `linux/tracepoint.h`.

## Integration points
Deeply integrated with io_uring core for latency/debug tooling around asynchronous IO request state transitions.

## Risks
High-frequency events can be expensive; request pointers and user_data require careful correlation because objects may be reused.

## Test/build signals
Build validates many tracepoint call sites; runtime signal is `events/io_uring/*` while running io_uring workloads or fault injection.
