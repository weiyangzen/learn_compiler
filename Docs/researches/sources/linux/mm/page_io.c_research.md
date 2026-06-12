# Research: sources/linux/mm/page_io.c

## Purpose
`page_io.c` handles swap I/O for folios. It activates regular swapfiles, writes swapcache folios to filesystem or block-device swap, reads them back, batches filesystem swap I/O, and optimizes zero-filled or zswap-backed pages.

## Important APIs and Data Structures
- `generic_swapfile_activate()` maps a swapfile into swap extents after checking block continuity and page alignment.
- `swap_writeout()` is the high-level write path that frees stale swapcache, prepares architecture state, uses zeromap, tries zswap, and delegates to `__swap_writepage()`.
- `__swap_writepage()`, `swap_write_unplug()`, `swap_read_folio()`, and `__swap_read_unplug()` are the main I/O entry points.
- `struct swap_iocb` batches `bio_vec` entries for filesystem swap `->swap_rw()`.
- `sis->zeromap` tracks swap entries known to contain zero pages.

## Control Flow
Writeout first avoids unnecessary I/O for freed or zero-filled folios, clears stale zeromap bits for nonzero data, attempts `zswap_store()`, checks memcg zswap writeback policy, then chooses filesystem swap, synchronous block I/O, or asynchronous block I/O based on `swap_info_struct` flags. Readback first checks zeromap, then zswap, then dispatches to filesystem or block paths. Completion callbacks mark folios uptodate, unlock them, finish writeback, redirty failed writes, and update VM/memcg/mTHP counters.

## Dependencies
This file depends on swap metadata (`swap_info_struct`, swap entries and extents), block layer BIOs, filesystem `address_space_operations->swap_rw`, zswap, memcg and blkcg accounting, delay accounting, PSI memory stall accounting, kmap-local access, and architecture swap preparation hooks.

## Integration Points
Swap activation uses `bmap()` and `add_swap_extent()`. I/O paths are called by reclaim and fault swap-in code. Memcg blkcg association connects swap BIOs to I/O cgroups. zswap and zeromap integrate with swap cache semantics and per-object-cgroup statistics.

## Risks
Swapfile activation rejects holes and non-page-aligned discontinuities. Partial zeromap coverage for large folios is treated as an error-like condition. Filesystem swap batching depends on contiguous offsets and correct unplugging. Failed writes must redirty pages to avoid data loss. The code intentionally uses `data_race()` for stable swap flags, which relies on those flags not changing for the tested capabilities.

## Test/Build Signals
Build signals include configurations for swap, zswap, memcg, blkcg, and THP/mTHP counters. Runtime signals are ratelimited read/write error logs, `swapon: swapfile has holes`, `VM_BUG_ON_FOLIO` assertions for invalid swapcache or locked states, and swap event counters such as `PSWPOUT`, `PSWPIN`, `SWPOUT_ZERO`, and `SWPIN_ZERO`.
