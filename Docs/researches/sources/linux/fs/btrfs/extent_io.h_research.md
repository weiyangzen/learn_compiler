# Research: sources/linux/fs/btrfs/extent_io.h

## Purpose

`extent_io.h` declares the public Btrfs extent-I/O and extent-buffer interface used by data read/writeback, btree metadata I/O, folio private-state management, and metadata memory accessors. It defines `struct extent_buffer`, buffer state bits, page operation flags, extent-change tracking helpers, and the exported functions implemented mostly in `extent_io.c`.

## Important APIs and Data Structures

- `EXTENT_BUFFER_*` bit indices describe runtime state for metadata buffers: uptodate, dirty, tree reference, stale, writeback, unmapped, write error, zoned zeroout, and reading.
- `PAGE_UNLOCK`, `PAGE_START_WRITEBACK`, `PAGE_END_WRITEBACK`, and `PAGE_SET_ORDERED` are operation bits for batched folio state updates.
- `EXTENT_FOLIO_PRIVATE` is the non-subpage folio-private sentinel for Btrfs data folios.
- Bitmap byte macros (`BIT_BYTE`, `BYTE_MASK`, `BITMAP_FIRST_BYTE_MASK`, `BITMAP_LAST_BYTE_MASK`) support little-endian on-disk bitmap item manipulation at byte granularity.
- `struct extent_buffer` is the core metadata block abstraction. It stores logical `start`, `len`, folio size/shift, state flags, fs owner, optional contiguous `addr`, refcount/lock state, read mirror, writeback inhibitors, log index, RCU head, tree lock, folio array, and optional debug leak/owner fields.
- `struct btrfs_eb_write_context` carries writeback control, current extent buffer, and zoned block group for metadata writeback.
- `struct extent_changeset` records bytes changed and optionally the exact ranges changed through a `ulist`; `EXTENT_CHANGESET_BYTES_ONLY` is a sentinel that disables range allocation.

## Control Flow

The header organizes callers into several API families. Data I/O entry points are `btrfs_read_folio()`, `btrfs_readahead()`, `btrfs_writepages()`, `extent_write_locked_range()`, `extent_clear_unlock_delalloc()`, and `find_lock_delalloc_range()` for sanity-test builds. Folio release/invalidation paths use `try_release_extent_mapping()`, `try_release_extent_buffer()`, `extent_invalidate_folio()`, `set_folio_extent_mapped()`, and `clear_folio_extent_mapped()`.

Metadata buffer lifecycle flows through cache initialization, allocation/find/clone/read/free functions, dirty/uptodate state setters, writeback waiting, and readahead helpers. Memory access flows through range-safe helpers for compare, read, user-copy, write, copy, move, zero, and bitmap operations. Inline helpers compute folio-relative offsets for normal page-sized metadata, multi-page metadata, and subpage metadata.

Extent changeset helpers initialize, preallocate, release, and free range-change accounting. Callers can choose byte-only mode when they only need aggregate changed byte counts and want to avoid allocations.

## Dependencies

The header depends on Linux rbtrees, refcounts, FIEMAP types, Btrfs on-disk tree definitions, spinlocks, atomics, rwsems, lists, slab allocation, and Btrfs helpers from `messages.h`, `ulist.h`, and `misc.h`. It forward-declares most Btrfs objects (`btrfs_fs_info`, `btrfs_inode`, `btrfs_root`, transaction handles, tree parent checks) to keep include coupling controlled.

## Integration Points

- VFS address-space operation tables include the declared read, write, readahead, invalidate, and release callbacks.
- Btree code uses `struct extent_buffer` and memory helpers to access on-disk node/leaf content without caring whether the buffer is contiguous or split across folios.
- Transaction code can inhibit metadata writeback with `btrfs_inhibit_eb_writeback()` and release all inhibitors with `btrfs_uninhibit_all_eb_writeback()`.
- Sanity tests use `alloc_test_extent_buffer()` and optionally `find_lock_delalloc_range()`.
- FIEMAP and other tree-walking code can clone extent buffers using `btrfs_clone_extent_buffer()` when it needs a private stable leaf.

## Risks

- `struct extent_buffer` is shared across many subsystems; field layout and state-bit semantics must stay synchronized with allocation, writeback, release, and metadata accessor code.
- Offset helpers are sensitive to subpage and multi-folio layouts. Misusing folio index/offset helpers can access the wrong part of a metadata block.
- `extent_changeset` byte-only mode uses a sentinel in `range_changed.prealloc`; code that assumes normal `ulist` ownership could free or dereference the sentinel incorrectly.
- Public prototypes expose locking-sensitive functions, but the required locks are mostly documented in implementations rather than encoded in types.

## Test and Build Signals

- Header changes should trigger rebuilds of Btrfs data I/O, metadata tree, transaction, file, and test code.
- Compile configurations to watch include `CONFIG_BTRFS_DEBUG`, `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`, subpage block sizes, and 32-bit builds.
- Runtime signals include metadata access assertions, leak debug checks, btree read/writeback tests, release-folio behavior under memory pressure, and delalloc/writeback tests.
