# Research: sources/linux/mm/readahead.c

## Purpose

`readahead.c` implements page-cache readahead policy and execution. It initializes file readahead state, decides synchronous and asynchronous readahead window sizes, allocates folios into the page cache, submits filesystem read operations, implements the `readahead(2)` syscall through `fadvise`, and lets filesystems expand an active readahead request.

## Important APIs and Data Structures

- Exported APIs: `file_ra_state_init()`, `page_cache_ra_unbounded()`, `page_cache_sync_ra()`, `page_cache_async_ra()`, and `readahead_expand()`.
- Other public entry points: `force_page_cache_ra()` and `ksys_readahead()`.
- Internal helpers: `read_pages()`, `ractl_alloc_folio()`, `do_page_cache_ra()`, `get_init_ra_size()`, `get_next_ra_size()`, `ra_alloc_folio()`, `page_cache_ra_order()`, and `ractl_max_pages()`.
- Core data structures: `struct file_ra_state`, `struct readahead_control`, `struct address_space`, `struct address_space_operations`, and folios in `mapping->i_pages`.

## Control Flow

`file_ra_state_init()` seeds a file's readahead limit from the backing device and initializes `prev_pos`. `page_cache_sync_ra()` handles cache misses from foreground reads. It disables or forces readahead for random mode, disabled windows, or congested block cgroups; otherwise it detects sequential patterns using `prev_pos` and page-cache misses, computes a new window, and calls `page_cache_ra_order()`.

`page_cache_async_ra()` is triggered when a folio marked with the readahead flag is consumed. It clears the flag, validates congestion and state, grows the window with `get_next_ra_size()`, increases folio order preference, aligns the end of the next window, and submits more readahead through `page_cache_ra_order()`.

`page_cache_ra_order()` tries to allocate large folios when the mapping supports them. It clamps order by mapping limits and window size, allocates aligned folios into the page cache, marks the lookahead folio, tracks workingset state, and calls `read_pages()`. If large-folio insertion fails because the cache already has entries or allocation fails, it falls back to `do_page_cache_ra()`.

`page_cache_ra_unbounded()` is the low-level allocator/submission path. It requires the mapping invalidate lock, aligns the starting index, preallocates folios, skips already-present entries by flushing the current batch, marks the lookahead folio, and calls `read_pages()`. `read_pages()` dispatches to `aops->readahead()` if present, otherwise calls `aops->read_folio()` per folio, wrapping I/O submission in a block plug and PSI memstall accounting when needed.

`ksys_readahead()` validates the file descriptor and file type, then delegates to `vfs_fadvise(..., POSIX_FADV_WILLNEED)`. `readahead_expand()` grows an active request before and after the current window by inserting locked folios until it hits existing cache entries or allocation failures.

## Dependencies

This file depends on the page cache XArray, folio allocation and insertion, backing-device readahead limits, block plugging, blk-cgroup congestion checks, PSI memstall accounting, fadvise, syscall fd handling, and filesystem `address_space_operations`. Tracepoints come from `trace/events/readahead.h`.

## Integration Points

Filesystem code receives readahead through `aops->readahead()` or `aops->read_folio()`, and can call `readahead_expand()` while handling a request. Generic file read paths update and consume `struct file_ra_state`. Userspace integrates through `readahead(2)` and through read patterns that drive sync/async policy. Block layer integration happens through `blk_start_plug()` and `blk_finish_plug()`.

## Risks

Window sizing must avoid over-reading random workloads while ramping fast enough for sequential streams. Large-folio alignment and EOF clamping are subtle, especially when mapping minimum folio order is greater than zero. The code relies on `mapping->invalidate_lock` in low-level paths to coordinate page-cache insertion. `read_pages()` must clean up folios left unconsumed by a filesystem `readahead()` implementation. Dirty interactions with blk-cgroup congestion, random file mode, and zero `ra_pages` can silently reduce readahead to forced single-page behavior.

## Test and Build Signals

Tests should cover sequential reads, interleaved sequential reads, random reads, first-page reads, oversized reads, congestion behavior, large-folio mappings, EOF boundaries, page-cache collisions, and filesystem paths with either `readahead` or only `read_folio`. Syscall tests should cover bad fd, non-readable fd, unsupported file types, anonymous files, and valid regular/block files. Tracepoints provide visibility into sync, async, ordered, and unbounded readahead decisions.
