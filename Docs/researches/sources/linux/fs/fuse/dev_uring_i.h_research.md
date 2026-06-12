# Research: sources/linux/fs/fuse/dev_uring_i.h

## Purpose
`dev_uring_i.h` declares the internal data model and call surface for FUSE io-uring transport support. It also provides no-op stubs when `CONFIG_FUSE_IO_URING` is disabled, keeping the rest of FUSE buildable without conditionalizing every call site.

## Important APIs and Data Structures
The header defines `enum fuse_ring_req_state`, `struct fuse_ring_ent`, `struct fuse_ring_queue`, and `struct fuse_ring`. It declares transport hooks such as `fuse_uring_enabled()`, `fuse_uring_destruct()`, `fuse_uring_stop_queues()`, `fuse_uring_abort_end_requests()`, `fuse_uring_cmd()`, `fuse_uring_queue_fuse_req()`, `fuse_uring_queue_bq_req()`, `fuse_uring_remove_pending_req()`, and `fuse_uring_request_expired()`. Inline helpers include `fuse_uring_abort()`, `fuse_uring_wait_stopped_queues()`, and `fuse_uring_ready()`.

## Control Flow
When io-uring is enabled, a `fuse_ring` owns multiple `fuse_ring_queue` objects, each with entry lists for available, waiting-with-request, commit, userspace, released, foreground request, and background request states. Inline abort checks `queue_refs` before ending requests and stopping queues. Wait-stopped blocks until all queue references are gone. Readiness is true only when the connection has a ring and the ring has been marked ready.

## Dependencies
The header depends on `fuse_i.h`, io-uring command types through the implementation, FUSE request queues, waitqueues, delayed work, atomic counters, spinlocks, and list heads.

## Integration Points
`dev.c` includes this header to call io-uring hooks from timeout, queueing, abort, wait, and file-operation setup paths. `dev_uring.c` provides the concrete implementation behind these declarations.

## Risks
State names in the enum document required transitions; mismatches lead to teardown warnings and stuck queue references. The disabled stubs must preserve behavior of the classic transport by returning false or doing nothing. Inline abort intentionally avoids taking action when no ring exists.

## Test/Build Signals
Signals include both enabled and disabled `CONFIG_FUSE_IO_URING` builds, static checking of declarations against `dev_uring.c`, abort/wait behavior with active queue refs, and ensuring classic FUSE behavior is unchanged when stubs are compiled.
