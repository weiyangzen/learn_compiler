# Research: sources/linux/fs/btrfs/subpage.c

## Purpose

`subpage.c` implements Btrfs folio state tracking when the filesystem sector or metadata node size is smaller than the memory folio size. It provides per-sector bitmaps for uptodate, dirty, writeback, ordered, checked, and locked state so multiple Btrfs sectors or metadata extent buffers can share one folio without losing IO and locking granularity.

The file supports both metadata and data folios. Metadata subpage support is centered on extent-buffer ranges inside a folio, while data support provides generic folio and clamped range helpers for call sites that may operate on regular or subpage folios.

## Important APIs and Data Structures

- `btrfs_attach_folio_state()` allocates and attaches a `btrfs_folio_state` to a folio when subpage handling is required.
- `btrfs_detach_folio_state()` removes and frees attached subpage state.
- `btrfs_alloc_folio_state()` sizes the flexible bitmap array as `btrfs_bitmap_nr_max * blocks_per_folio` and initializes metadata `eb_refs` or data `nr_locked`.
- `btrfs_folio_inc_eb_refs()` and `btrfs_folio_dec_eb_refs()` protect metadata folio private state while extent buffers are being allocated or freed.
- `btrfs_folio_set_lock()`, `btrfs_folio_end_lock()`, and `btrfs_folio_end_lock_bitmap()` bridge ordinary folio locking with per-sector locked bitmap accounting.
- `btrfs_subpage_set_*()`, `btrfs_subpage_clear_*()`, and `btrfs_subpage_test_*()` manipulate per-sector bitmaps for uptodate, dirty, writeback, ordered, and checked state.
- Macro-generated `btrfs_folio_*()`, `btrfs_folio_clamp_*()`, and `btrfs_meta_folio_*()` wrappers select regular folio operations or subpage bitmap operations as appropriate.
- `btrfs_subpage_clear_and_test_dirty()` and `btrfs_meta_folio_clear_and_test_dirty()` clear dirty state and report whether the folio has no remaining dirty subranges.
- `btrfs_folio_assert_not_dirty()`, `btrfs_subpage_dump_bitmap()`, and `btrfs_get_subpage_dirty_bitmap()` provide assertion and diagnostic support.

## Control Flow

Subpage state is attached when a folio is prepared for metadata or data use. Metadata attachment is skipped when `nodesize >= PAGE_SIZE`; data attachment is skipped when the filesystem sector size is not smaller than the folio size. Allocation initializes a spinlock and either metadata `eb_refs` or data `nr_locked`.

Most bitmap operations start by calculating a start bit from the folio-relative byte offset, the filesystem sector size, and the bitmap class offset. `btrfs_subpage_assert()` verifies that the folio has private state, that ranges are sector-aligned, and that mapped folios receive ranges inside the folio.

Setting state updates the relevant bitmap under `bfs->lock` and then mirrors aggregate state to the folio when all sectors require it. For example, setting all uptodate bits marks the folio uptodate; setting dirty bits marks the folio dirty; setting writeback starts folio writeback if needed.

Clearing state removes range bits and clears aggregate folio state when the entire bitmap becomes zero. Dirty clearing reports whether this was the final dirty range so metadata callers can decide when to clear the folio dirty bit. Writeback clearing ends folio writeback only when no writeback bits remain.

Lock handling is special. `btrfs_folio_set_lock()` records subpage-locked sectors for a folio already locked by normal folio locking and increments `nr_locked`. `btrfs_folio_end_lock()` clamps the range to the folio, clears locked bits, decrements `nr_locked`, and unlocks the folio only after the last subrange is unlocked. Bitmap-based unlock handles compressed or async ranges that pass a precomputed lock bitmap.

Macro-generated wrappers provide three call styles: direct subpage-only operations, data folio operations that fall back to normal folio state when subpage is not active, and metadata extent-buffer operations that use `eb->start` and `eb->len`.

## Dependencies

The file includes slab allocation, Btrfs messages, `subpage.h`, and `btrfs_inode.h`. It depends on `struct btrfs_fs_info` sector and node size fields, `struct extent_buffer` range metadata via declarations in the header path, folio APIs, kernel bitmaps, atomic counters, spinlocks with irqsave, and Btrfs assertion/warning helpers.

## Integration Points

- Metadata extent-buffer allocation and teardown use `btrfs_folio_inc_eb_refs()` and `btrfs_folio_dec_eb_refs()` to keep folio private state alive.
- Extent IO and writeback paths use the generated folio helpers to maintain dirty, writeback, uptodate, ordered, and checked state for sector ranges.
- Compression and async delalloc paths rely on the locked bitmap helpers to unlock only completed subranges.
- Metadata writeback uses `btrfs_meta_folio_*()` helpers so multiple extent buffers sharing one folio can track state independently.
- Debug/assert paths call `btrfs_subpage_dump_bitmap()` and `btrfs_folio_assert_not_dirty()` when bitmap state disagrees with expectations.

## Risks

- Range inputs must be sector-aligned and inside the folio. Incorrect start or length values corrupt unrelated bitmap bits or trigger assertions.
- Aggregate folio state must stay consistent with per-sector bitmaps. Clearing folio dirty or writeback too early can break writeback ordering or lose dirty metadata.
- `nr_locked` and locked bitmap updates must match. An undercount unlocks a folio while subranges are still active; an overcount leaves folios permanently locked.
- Metadata and data use different union members in `btrfs_folio_state`. Passing the wrong `enum btrfs_folio_type` can make `eb_refs` and `nr_locked` overlap incorrectly.
- `btrfs_subpage_clamp_range()` permits zero-length ranges for out-of-range folios; callers must tolerate no-op bitmap operations.
- The writeback helper intentionally preserves the writeback tag for still-dirty folios. Simplifying it to ordinary folio writeback can violate sync ordering.

## Test/Build Signals

- Build coverage should include `PAGE_SIZE` larger than Btrfs sectorsize or nodesize so subpage branches compile and run.
- Metadata tests should cover multiple extent buffers sharing one folio, dirty/writeback transitions, and final dirty-range clearing.
- Data tests should cover regular folio fallback and subpage bitmap handling for the same generated APIs.
- Compression or async delalloc tests should exercise `btrfs_folio_set_lock()`, range unlock, bitmap unlock, and final folio unlock.
- Assertion-enabled runs should verify `btrfs_folio_assert_not_dirty()` catches stale dirty bitmap bits.
- Writeback tests should include `WB_SYNC_ALL` style flows where dirty and writeback state overlap.
