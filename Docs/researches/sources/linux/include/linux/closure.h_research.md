# Research: sources/linux/include/linux/closure.h

## Purpose
This header defines a closure/refcount continuation mechanism used to wait for asynchronous work either synchronously or by scheduling a continuation function.

## Important APIs/Data Structures
`struct closure` stores a work item, continuation function, workqueue, parent closure, atomic remaining count, and optional debug metadata. `struct closure_waitlist` holds waiters. APIs and macros include `closure_init()`, `closure_get()`, `closure_put()`, `closure_sync()`, `closure_wait()`, `closure_wake_up()`, `continue_at()`, `closure_return()`, `closure_call()`, and wait-event helpers.

## Control Flow
Closures start with a running reference. Callers add references for pending work with `closure_get()` and drop them in completion paths with `closure_put()`. When the count reaches the continuation threshold, `continue_at()` schedules or runs the next closure function. Synchronous waiters call `closure_sync()` or timeout variants until outstanding work completes.

## Dependencies
It depends on llist, scheduler/task-stack helpers, workqueues, atomics, and optional debug closure support. The debug path uses magic values and records call-site instruction pointers.

## Integration Points
The header integrates asynchronous kernel work, wait lists, and workqueue continuations. Parent closures model nested asynchronous control flow and propagate completion upward.

## Risks
The API has strict ownership rules: references obtained by `closure_get()` must be released by `closure_put()`, while the running reference should leave through `continue_at()` or `closure_return()`. A closure can only wait on one waitlist at a time. Misuse can race continuations before all work is submitted.

## Test/Build Signals
Build signals include workqueue and atomic API availability plus optional `CONFIG_DEBUG_CLOSURES`. Runtime signals include no debug BUGs, expected timeout behavior, and continuations running only after all referenced work completes.
