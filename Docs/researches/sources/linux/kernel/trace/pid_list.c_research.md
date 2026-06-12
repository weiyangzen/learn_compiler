# Research: sources/linux/kernel/trace/pid_list.c

## Purpose

`pid_list.c` implements the sparse PID bitmap used by tracing PID filters. It provides fast membership checks for scheduler paths, mutation helpers for adding/removing PIDs, iteration helpers for tracefs display, and allocation/free logic for a chunked three-level bitmap described in `pid_list.h`.

The implementation is optimized for sparse PID sets. It allocates upper and lower chunks on demand, keeps small free-list caches, and refills those caches asynchronously with `irq_work` when they run low.

## Important APIs/Data Structures

- `trace_pid_list_is_set(struct trace_pid_list *pid_list, unsigned int pid)`: lockless-style membership test using seqcount retry.
- `trace_pid_list_set(struct trace_pid_list *pid_list, unsigned int pid)`: add a PID, allocating upper/lower chunks from caches as needed.
- `trace_pid_list_clear(struct trace_pid_list *pid_list, unsigned int pid)`: clear a PID and return empty chunks to free lists.
- `trace_pid_list_next(struct trace_pid_list *pid_list, unsigned int pid, unsigned int *next)`: find the next set PID at or after the requested PID.
- `trace_pid_list_first(struct trace_pid_list *pid_list, unsigned int *pid)`: find the first set PID.
- `trace_pid_list_alloc()` and `trace_pid_list_free()`: lifecycle management.
- `get_lower_chunk()`, `get_upper_chunk()`, `put_lower_chunk()`, `put_upper_chunk()`: free-list helpers protected by the list lock.
- `pid_split()` and `pid_join()`: convert between PID and upper1/upper2/lower indices.
- `pid_list_refill_irq()`: asynchronous cache replenishment worker.

The code uses `struct trace_pid_list`, `union upper_chunk`, and `union lower_chunk` from `pid_list.h`.

## Control Flow

Allocation creates a zeroed `trace_pid_list`, initializes `refill_irqwork`, `raw_spinlock_t`, and `seqcount_raw_spinlock_t`, then preallocates up to `CHUNK_ALLOC` upper chunks and `CHUNK_ALLOC` lower chunks for the caches.

Membership checks split the PID into three indices, read `pid_list->upper[upper1]`, then the corresponding lower chunk, and test the lower bit. They run under `read_seqcount_begin()`/`read_seqcount_retry()` so concurrent writers can be detected without taking the raw spinlock.

Adding a PID takes `pid_list->lock`, begins a seqcount write section, obtains or allocates upper and lower chunks from the caches, sets the lower bit, and ends the write section. When a cache falls to `CHUNK_REALLOC` or below, `get_upper_chunk()` or `get_lower_chunk()` queues `refill_irqwork` instead of allocating inline.

Clearing a PID takes the same lock and seqcount write section, clears the lower bit, and checks whether the lower chunk is empty. Empty lower chunks are returned to the lower cache. If that makes the containing upper chunk empty, the upper chunk is returned to the upper cache and the root pointer is cleared.

Iteration takes the raw spinlock and walks upper1, upper2, and lower bitmaps with `find_next_bit()`. It returns `-1` when no further PID is present, `-EINVAL` for invalid PIDs, and `-ENODEV` for a missing list.

The refill irq work computes cache deficits under the lock, releases the lock to allocate with `GFP_NOWAIT`, then reacquires the lock to splice newly allocated chunks into the caches. If allocations succeeded fully but chunks were consumed while unlocked, it loops to refill again.

Freeing synchronizes pending irq work, frees cached chunks, frees all active lower chunks under every active upper chunk, frees active upper chunks, and finally frees the list.

## Dependencies

The file includes spinlock, seqlock, irq_work, slab allocation, and local `trace.h`. It depends on constants and structures in `pid_list.h`, bitmap helpers, PID limits from kernel headers, and tracing allocation helpers such as `kzalloc_obj()`.

The implementation is designed for call sites that may run with scheduler runqueue locks held. That is why mutation paths do not perform normal blocking allocations while holding the raw spinlock and instead rely on preallocated caches plus asynchronous refill.

## Integration Points

The direct consumers are tracing PID filter helpers, especially function tracing PID filters in `ftrace.c` and likely generic trace PID parsing/display helpers declared in `trace.h`.

Scheduler integration is indirect. The membership test is intended for schedule-time checks when deciding whether a task should be traced. Fork/exit filter propagation can call set/clear helpers to track child or exiting tasks.

Tracefs PID list display uses `trace_pid_list_first()` and `trace_pid_list_next()` via higher-level sequence helpers.

## Risks

Cache exhaustion can make `trace_pid_list_set()` return `-ENOMEM` even if the system has memory, because it cannot allocate in the locked scheduler-sensitive path. Correctness depends on `pid_list_refill_irq()` keeping caches replenished.

The seqcount protects readers from torn updates, but only if all writers wrap mutations with `write_seqcount_begin()` and `write_seqcount_end()`. Any future mutation path must preserve that pattern.

`trace_pid_list_next()` holds the raw spinlock while scanning. Very sparse lists with high PIDs can require scanning many empty upper slots, although the hierarchy bounds the work.

Freeing must only occur after external RCU or reference users have stopped accessing the list. `trace_pid_list_free()` synchronizes only its own irq work; callers must handle broader publication lifetime.

PID validation rejects PIDs greater than or equal to `MAX_PID`, and `BUILD_BUG_ON(MAX_PID < PID_MAX_LIMIT)` assumes the configured PID limit remains inside the 30-bit design.

## Test/Build Signals

Build signals include successful compilation with tracing PID filters and `pid_list.h` users. `BUILD_BUG_ON(MAX_PID < PID_MAX_LIMIT)` catches incompatible PID limit changes at compile time.

Runtime signals include correct add/is_set/clear behavior, `-EINVAL` on out-of-range PIDs, `-ENODEV` on NULL lists, successful ordered iteration, chunk reuse after clears, and no negative free-chunk WARNs.

Stress tests should add and clear sparse high PIDs, force cache refill, exercise concurrent membership checks during mutations, and free lists after queued refill work to verify `irq_work_sync()` coverage.
