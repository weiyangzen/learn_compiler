# Research: sources/linux/fs/btrfs/subpage.h

## Purpose

`subpage.h` declares Btrfs subpage folio support. It defines the bitmap layout and state container used when a Btrfs sector or metadata node is smaller than a folio, exposes helpers for attaching per-folio state, and declares a family of per-range folio state operations for data and metadata paths.

## Important APIs and Data Structures

- The anonymous bitmap enum defines packed bitmap lanes: `uptodate`, `dirty`, `writeback`, `ordered`, `checked`, and `locked`.
- `struct btrfs_folio_state` stores a spinlock, either metadata `eb_refs` or data `nr_locked`, and a flexible `bitmaps[]` array containing all per-sector state lanes.
- `enum btrfs_folio_type` distinguishes metadata and data allocation semantics.
- `btrfs_meta_is_subpage()` checks whether metadata needs subpage handling by comparing `nodesize` to `PAGE_SIZE`.
- `btrfs_is_subpage()` checks whether a data folio contains multiple sectors and asserts that mapped folios belong to data inodes.
- `btrfs_attach_folio_state()`, `btrfs_detach_folio_state()`, `btrfs_alloc_folio_state()`, and `btrfs_free_folio_state()` manage the private state lifetime.
- `btrfs_folio_inc_eb_refs()` and `btrfs_folio_dec_eb_refs()` manage metadata extent-buffer references.
- `DECLARE_BTRFS_SUBPAGE_OPS()` declares the subpage, folio, clamped-folio, and metadata-folio operation families for each state class.
- `btrfs_folio_clamp_finish_io()` is a small error-cleanup helper that clears dirty, starts writeback, and ends writeback over a clamped range.
- Diagnostic and specialized helpers include `btrfs_subpage_clear_and_test_dirty()`, `btrfs_folio_assert_not_dirty()`, `btrfs_meta_folio_clear_and_test_dirty()`, `btrfs_get_subpage_dirty_bitmap()`, and `btrfs_subpage_dump_bitmap()`.

## Control Flow

Callers first determine whether metadata or data requires subpage handling with `btrfs_meta_is_subpage()` or `btrfs_is_subpage()`. If so, they attach `btrfs_folio_state` to the folio and then use the declared range helpers instead of manipulating folio state directly.

The declared operation families are intentionally split by caller assumptions. `btrfs_subpage_*()` requires an already subpage-backed folio and a range inside the folio. `btrfs_folio_*()` handles either subpage or regular data folios, but still expects a single-folio range. `btrfs_folio_clamp_*()` accepts a broader data range and truncates it to the folio. `btrfs_meta_folio_*()` works from an extent buffer range and has no clamp variant because metadata folios are limited by node size.

Dirty and lock helper declarations provide the escape hatches needed by writeback, error cleanup, metadata clear-and-test flows, and async delalloc locking.

## Dependencies

The header includes kernel spinlock, atomic, and size definitions plus `btrfs_inode.h`. It relies on folio APIs, address-space/inode relationships, Btrfs inode type checks, `struct btrfs_fs_info` sector/node sizing, and `struct extent_buffer` declarations available through included Btrfs headers.

## Integration Points

- `subpage.c` implements all declarations and macro-generated helpers.
- Extent-buffer and metadata IO code use metadata helpers so state follows the extent buffer rather than the whole folio.
- Data writeback, ordered extent, checked state, and delalloc code use the folio and clamped folio helpers for sector-sized ranges.
- Error cleanup can use `btrfs_folio_clamp_finish_io()` to clear dirty state while bracketing writeback transitions.
- Debugging paths consume dirty bitmaps and full bitmap dumps from the diagnostic declarations.

## Risks

- The bitmap enum values are used to construct function names and bitmap offsets. Renaming or reordering affects both ABI inside the Btrfs source and storage layout within `bitmaps[]`.
- `btrfs_folio_state` uses a union for metadata and data counters. The correct `btrfs_folio_type` must be used consistently for each folio.
- `btrfs_is_subpage()` asserts mapped folios are data inodes. Calling it on metadata dummy folios or unmapped metadata requires the metadata-specific helper instead.
- Metadata subpage support depends on `nodesize < PAGE_SIZE`; future large-folio metadata support would need this assumption revisited.
- The public helper families have subtly different range preconditions. Mixing subpage-only, folio, clamped, and metadata helpers can produce assertion failures or incorrect aggregate folio state.

## Test/Build Signals

- Builds should include subpage-capable configurations and regular page-size-equals-sector-size configurations to cover both paths.
- Tests should exercise every declared state family: uptodate, dirty, writeback, ordered, and checked.
- Metadata tests should verify `eb_refs` lifetime behavior when extent buffers share a folio.
- Data tests should verify clamped helpers for ranges that partially overlap or miss a folio.
- Assertion-enabled tests should validate precondition enforcement for alignment and folio range containment.
