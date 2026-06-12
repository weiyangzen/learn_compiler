# Research: sources/linux/drivers/infiniband/hw/hfi1/user_pages.c

## Purpose

`user_pages.c` centralizes HFI1 user-page pinning policy and accounting. It enforces per-process locked-memory limits, a driver cache-size cap, and per-context cache shares before long-term pinning user pages, then updates `mm->pinned_vm` on acquire/release.

## Important APIs/Data Structures

- `cache_size` is a module parameter in megabytes with default `256`, used as a per-cache page cap.
- `hfi1_can_pin_pages(struct hfi1_devdata *dd, struct mm_struct *mm, u32 nlocked, u32 npages)` decides whether adding `npages` to a cache that already holds `nlocked` pages is allowed.
- `hfi1_acquire_user_pages(struct mm_struct *mm, unsigned long vaddr, size_t npages, bool writable, struct page **pages)` pins pages with `FOLL_LONGTERM` and optional `FOLL_WRITE`.
- `hfi1_release_user_pages(struct mm_struct *mm, struct page **p, size_t npages, bool dirty)` unpins pages and decrements pinned accounting.

## Control Flow

`hfi1_can_pin_pages()` first checks `CAP_IPC_LOCK`. Without that capability, it converts `RLIMIT_MEMLOCK` into pages and rejects the request if current `mm->pinned_vm + npages` exceeds the process limit. It then allocates only one quarter of that limit to HFI1 caches and divides the allowance among user receive contexts (`num_rcv_contexts - first_dyn_alloc_ctxt`). Finally it enforces the `cache_size` module cap. If all checks pass, it returns true.

`hfi1_acquire_user_pages()` calls `pin_user_pages_fast()` with long-term pin flags. On success, it increments `mm->pinned_vm` by the number of pages actually pinned and returns that count. `hfi1_release_user_pages()` calls `unpin_user_pages_dirty_lock()` and decrements `mm->pinned_vm` when an `mm` is still available; close-after-signal paths may pass `NULL`.

## Dependencies

The file depends on Linux MM, scheduler/signal, device, and module APIs plus `hfi.h`. It uses `rlimit(RLIMIT_MEMLOCK)`, `capable(CAP_IPC_LOCK)`, `atomic64_read/add/sub` on `mm->pinned_vm`, `pin_user_pages_fast()`, and `unpin_user_pages_dirty_lock()`.

## Integration Points

Expected receive setup calls `hfi1_can_pin_pages()` and `hfi1_acquire_user_pages()` before programming TIDs, then `hfi1_release_user_pages()` during clear/invalidation. User SDMA pinning infrastructure also relies on this shared policy. The driver-level cache cap prevents unbounded page pinning when hardware resources do not otherwise limit a cache.

## Risks

Pinned-page accounting must match actual pins and releases. If callers release a different count than was acquired, `mm->pinned_vm` will drift. `hfi1_can_pin_pages()` assumes each context has one relevant cache and notes that concurrent fd sharing can reduce enforcement accuracy. The context-count divisor must be nonzero; the caller environment is expected to have dynamic contexts configured. Long-term pins can fail or return a partial count, and callers must handle partial success.

## Test/Build Signals

Runtime validation includes pin attempts below and above `RLIMIT_MEMLOCK`, with and without `CAP_IPC_LOCK`, cache-size pressure, partial pin failures, writable and read-only pin requests, and release during close when `mm` is `NULL`. Build signals include compatibility with the current `pin_user_pages_fast()` and `unpin_user_pages_dirty_lock()` APIs.
