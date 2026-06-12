# Research: sources/linux/drivers/android/binder/thread.rs

## Purpose
This Rust module implements the Binder per-thread endpoint used by userspace binder loopers. It owns thread-local work queues, transaction stack tracking, ioctl read/write handling, object translation during transaction submission, and wakeup behavior for blocking reads and `poll()`.

## Important APIs/Data Structures
- `Thread`: main per-thread object, holding the owning `Process`, current task, `SpinLock<InnerThread>`, wait condition variable, and list links for process ready queues.
- `InnerThread`: mutable state under the spinlock, including looper flags, death state, deferred and immediate work queues, current transaction stack head, and extended error payload.
- Scatter-gather helpers: `ScatterGatherState`, `ScatterGatherEntry`, `PointerFixupEntry`, `UnusedBufferSpace`, and `ParentFixupInfo` implement Binder buffer-object translation for `BINDER_TYPE_PTR` and `BINDER_TYPE_FDA`.
- Key methods: `copy_transaction_data`, `transaction`, `transaction_inner`, `reply_inner`, `oneway_transaction_inner`, `write`, `read`, `write_read`, `get_work`, `get_work_local`, `push_work`, `release`.
- `ThreadError`: reusable work item implementing `DeliverToRead` for BR-style error/return codes.

## Control Flow
`write_read()` is the top-level ioctl path. It first parses a `BinderWriteRead`, processes outbound commands through `write()`, then services inbound work through `read()`, and finally writes consumed byte counts back to userspace. `write()` iterates over BC_* commands, dispatching transaction commands into `transaction()` and ref/death/freeze management into `Process` helpers. `transaction()` classifies requests into synchronous calls, replies, or oneway sends and updates extended error state on failure.

Transaction submission flows through `copy_transaction_data()`, which allocates target-process buffer space, copies inline payload bytes, walks the offsets array, translates binder/handle/fd/ptr/fd-array objects, applies scatter-gather fixups, and optionally appends the sender security context. Synchronous sends update the thread transaction stack and defer `BR_TRANSACTION_COMPLETE` until a reply path resolves. `read()` chooses between local-only waiting and process-queue waiting depending on transaction-stack/looper state, repeatedly executes `DeliverToRead::do_work`, and may replace the initial `BR_NOOP` placeholder with `BR_SPAWN_LOOPER`.

## Dependencies
- Binder crate modules: `allocation`, `process`, `transaction`, `stats`, `defs`, and driver-wide delivery wrapper types such as `DArc`, `DLArc`, `DTRWrap`, and `BinderReturnWriter`.
- Kernel Rust APIs for task references, spinlocks, poll condition variables, intrusive lists, user memory access, and Linux security hooks.
- Binder UAPI object layouts from `kernel::uapi` and bindings constants from `kernel::bindings`.

## Integration Points
- Calls into `Process` for node lookup, handle resolution, refcount operations, death/freeze notifications, work queue registration, and buffer allocation/free lookup.
- Produces `Transaction` objects consumed by `transaction.rs`.
- Emits tracepoints through `crate::trace` for ioctl, command, return, wait-for-work, transaction, and fd-transfer visibility.
- Uses Linux security hooks to authorize binder object and file transfers across processes.

## Risks
- The object translation path is correctness-critical: offset alignment, ancestor tracking, parent fixup ordering, and scatter-gather copying all reject malformed user payloads, but any missed bound or ordering bug could become a memory safety issue.
- Work queue and transaction-stack state transitions rely on careful lock dropping and revalidation; races around thread death, reply delivery, and ready-thread registration are subtle.
- `copy_transaction_data()` performs multiple staged operations before final buffer ownership transfer, so partial-failure cleanup behavior is important to avoid leaks or stale outstanding transactions.

## Test/Build Signals
- This file is Rust Binder driver code and depends on the in-kernel Rust Binder stack building successfully.
- Direct coverage in the listed sources is indirect: allocator KUnit tests exercise the buffer subsystem used by transaction copying, but no dedicated thread-level tests are listed here.
- Trace hooks and debug printing provide runtime observability for validation in kernel test environments.
