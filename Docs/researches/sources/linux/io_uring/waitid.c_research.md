# Research: sources/linux/io_uring/waitid.c

## Purpose
Implements async `waitid` support for io_uring, allowing child-process state changes to complete requests through wait queues and task_work.

## Important APIs/Data Structures
`struct io_waitid` stores wait selector, pid, options, refs/cancel flags, wait-queue head, user siginfo pointer, and collected `waitid_info`. `struct io_waitid_async` from the header stores request and `wait_opts`. Public APIs are `io_waitid_prep`, `io_waitid`, `io_waitid_cancel`, and `io_waitid_remove_all`.

## Control Flow
Prep validates SQE fields, resolves pid/wait options into async wait state, and sets up user siginfo output. Issue attempts immediate wait processing; if the child is not ready, it installs a wait-queue entry. Wake callback captures readiness and queues task_work. Completion copies siginfo for native or compat userspace, removes wait-queue entries, drops pid refs, and completes. Cancel paths mark cancellation and wake/complete the request.

## Dependencies
Depends on kernel exit/wait internals, pid refs, wait queues, compat siginfo copying, cancel matching, and io_uring task_work/completion helpers.

## Integration Points
Cancellation and teardown call `io_waitid_cancel`/`io_waitid_remove_all`. Operation dispatch calls the prep/issue pair for waitid opcodes.

## Risks
Reference/cancel bits share atomic state and must avoid freeing while wake callbacks run. User siginfo copying is ABI-sensitive, especially compat layout. Wait-queue removal must handle races with child exit and cancellation.

## Test/Build Signals
Build validates access to `../kernel/exit.h` wait internals. Runtime signals include immediate waitid completion, async child exit completion, compat siginfo, cancellation by user data/task, and teardown removal.
