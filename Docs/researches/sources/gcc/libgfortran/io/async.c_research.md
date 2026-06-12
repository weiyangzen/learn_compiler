# Research: sources/gcc/libgfortran/io/async.c

## Purpose
Implements libgfortran’s asynchronous I/O worker thread, request queue management, wait operations, and shutdown path when threading support is available.

## Important APIs and Data Structures
- `transfer_queue`: singly linked queue node describing an async action.
- `async_unit`: queue, locks, condition variables, pending PDT, IDs, and error state; defined in `async.h`.
- `async_io(...)`: worker thread main loop.
- Queue APIs: `enqueue_transfer`, `enqueue_done_id`, `enqueue_done`, `enqueue_data_transfer_init`, `enqueue_close`.
- Synchronization/error APIs: `async_wait_id`, `async_wait`, `collect_async_errors`, `async_close`, `init_async_unit`.

## Control Flow
`init_async_unit` allocates state, initializes condition variables and locks, spawns the worker, and attaches the unit to `gfc_unit`. The worker waits for queued operations, then executes them serially under a split-lock design: `lock` protects the queue and bookkeeping, `io_lock` protects actual data transfer sequencing. Request types include initialization of a new transfer context, scalar or array transfers, read/write finalization, and close. Completed ID-bearing operations advance the low-watermark and signal waiters. Wait functions either block for a specific ID or for queue emptiness, then translate stored asynchronous errors into the caller’s synchronous error path. When `ASYNC_IO` is disabled, the file compiles dummy no-op implementations.

## Dependencies
- `libgfortran.h`, `io.h`, `fbuf.h`, `format.h`, `unix.h`, and `async.h`.
- GCC thread abstraction `gthr.h`.
- Data transfer worker hooks such as `data_transfer_init_worker`, `transfer_array_inner`, `st_write_done_worker`, and `st_read_done_worker`.

## Integration Points
This file is deeply integrated with the rest of libgfortran I/O. It owns the lifetime of per-unit asynchronous execution, coordinates with higher-level data-transfer statements through copied `st_parameter_dt` state, and is consulted by close/flush/rewind/backspace operations before they manipulate the underlying unit.

## Risks
- Concurrency correctness depends on a nontrivial lock and condition-variable protocol defined partly through macros in `async.h`.
- Errors are stored out-of-band and replayed later; mismatched `cmp` pointers or missed waits could obscure the original failure site.
- `update_pdt` frees the old PDT copy on replacement, so callers must not hold stale references.

## Test/Build Signals
The major build signal is `ASYNC_IO`. Runtime validation should cover queue ordering, wait-by-ID semantics, interaction with synchronous file-positioning operations, error propagation, and clean worker shutdown without leaked queued nodes or held locks.
