# Research: sources/linux/io_uring/epoll.c

## Purpose
`epoll.c` implements io_uring operations for `epoll_ctl` and `epoll_wait`-style event retrieval.

## Important APIs/Data Structures
`struct io_epoll` stores epoll fd, operation, target fd, and optional `struct epoll_event`. `struct io_epoll_wait` stores max events and userspace event buffer. Public functions are `io_epoll_ctl_prep()`, `io_epoll_ctl()`, `io_epoll_wait_prep()`, and `io_epoll_wait()`.

## Control Flow
Ctl prep validates reserved SQE fields and copies an event from userspace only for operations requiring one. Ctl issue calls `do_epoll_ctl()` with a nonblock hint and may return `-EAGAIN` for retry. Wait prep stores event buffer and max count; wait issue calls `epoll_sendevents()` and returns `-EAGAIN` when no events are ready.

## Dependencies
The file depends on eventpoll internals, io_uring request storage, UAPI SQE fields, and userspace copy helpers.

## Integration Points
Opcode dispatch uses declarations in `epoll.h`. Completion result handling follows normal io_uring CQE conventions with `req_set_fail()` on errors.

## Risks
The event copy happens during prep, so bad userspace pointers fail before issue. Nonblocking ctl behavior must preserve `-EAGAIN` retry semantics. `epoll_wait` uses `req->file`, so file assignment by core io_uring must be correct.

## Test/Build Signals
Compiled only with `CONFIG_EPOLL`. Runtime tests should compare io_uring epoll operations to direct epoll syscalls, including no-event retry cases.
