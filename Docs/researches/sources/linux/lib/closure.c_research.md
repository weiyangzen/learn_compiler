# Research: sources/linux/lib/closure.c

## Purpose
`closure.c` implements asynchronous closure reference-counting, continuation, wait-list, synchronization, and optional debug tracking infrastructure.

## Important APIs and Data Structures
- Public APIs: `closure_sub()`, `closure_put()`, `__closure_wake_up()`, `closure_wait()`, `__closure_sync()`, `closure_return_sync()`, and `__closure_sync_timeout()`.
- Debug APIs under `CONFIG_DEBUG_CLOSURES`: `closure_debug_create()` and `closure_debug_destroy()`.
- Key state: `struct closure`, atomic `remaining` flags, `struct closure_waitlist`, closure work item, parent pointer, continuation function, and `struct closure_syncer`.

## Control Flow
`closure_put()` and `closure_sub()` decrement the encoded reference/flag state and call `closure_put_after_sub()` to either queue the continuation, run a destructor, or put the parent. Waiters add closures to lockless lists with a held reference; wakeup reverses the list to preserve FIFO order and releases each wait reference. Sync helpers install a continuation that wakes the current task and then sleep until completion or timeout.

## Dependencies
The file depends on `linux/closure.h`, atomics with release/acquire ordering, workqueues, lockless lists, scheduler state changes, RCU for wakeup task pointer access, debugfs, seq_file, and optional debug closure tracking.

## Integration Points
Used by asynchronous subsystems that need structured completion and parent/child lifetime management. Debug mode exposes live closures through a `debugfs` file named `closures`.

## Risks
- Encoded flag/refcount state is subtle; incorrect direct manipulation can leave guard bits or stale running/waiting flags.
- Timeout undo logic in `__closure_sync_timeout()` is race-sensitive.
- Waiting twice on the same closure is rejected, so callers must handle false returns from `closure_wait()`.
- Debug tracking requires correct create/destroy pairing.

## Test/Build Signals
- Tests should cover continuation queueing, destructor path, parent put propagation, wait/wake FIFO behavior, sync, timeout, and return-sync semantics.
- Build with `CONFIG_DEBUG_CLOSURES` and inspect debugfs output for live closure accounting.
