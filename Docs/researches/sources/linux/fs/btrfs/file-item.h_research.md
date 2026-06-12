# Research: sources/linux/fs/btrfs/file-item.h

## Purpose

`file-item.h` declares the Btrfs helpers for file extent items and checksum items. It is the narrow interface between inode/file extent manipulation, ordered-write checksum collection, bio checksum lookup/calculation, and conversion from on-disk `BTRFS_EXTENT_DATA_KEY` items into in-memory extent maps.

## Important APIs/data structures

- Inline extent sizing helpers:
  - `BTRFS_FILE_EXTENT_INLINE_DATA_START` gives the payload offset inside `struct btrfs_file_extent_item`.
  - `BTRFS_MAX_INLINE_DATA_SIZE()` computes the largest inline payload for a filesystem leaf.
  - `btrfs_file_extent_inline_item_len()`, `btrfs_file_extent_inline_start()`, and `btrfs_file_extent_calc_inline_size()` translate between item sizes and inline payload sizes.
- Checksum APIs:
  - `btrfs_lookup_bio_sums()` fills `struct btrfs_bio` checksum storage for reads.
  - `btrfs_csum_one_bio()` calculates write checksums into ordered sums, optionally asynchronously.
  - `btrfs_alloc_dummy_sum()` creates an ordered-sum shell for nodatasum zoned writes.
  - `btrfs_lookup_csums_range()`, `btrfs_lookup_csums_list()`, and `btrfs_lookup_csums_bitmap()` expose checksum range lookup in list or bitmap/buffer form.
  - `btrfs_insert_data_csums()` and `btrfs_del_csums()` modify checksum tree items under a transaction.
- File extent APIs:
  - `btrfs_lookup_file_extent()` wraps btree lookup for `BTRFS_EXTENT_DATA_KEY`.
  - `btrfs_insert_hole_extent()` inserts a regular file extent item with zero disk address.
  - `btrfs_extent_item_to_extent_map()` translates on-disk file extent metadata to `struct extent_map`.
  - `btrfs_file_extent_end()` returns the non-inclusive logical end of a file extent item.
- Inode extent-range tracking:
  - `btrfs_inode_set_file_extent_range()` and `btrfs_inode_clear_file_extent_range()` update the inode `file_extent_tree` dirty bitmap.
  - `btrfs_inode_safe_disk_i_size_write()` safely advances or clamps `disk_i_size` based on holes and `NO_HOLES`.

## Control flow

This header has no runtime control flow beyond small inline calculations. Callers use it in three main flows: write I/O computes ordered checksums and later inserts them; read I/O looks up checksum items into a bio-local buffer; metadata operations look up, insert, delete, or translate file extent items while updating per-inode extent tracking.

## Dependencies

The header includes `linux/blk_types.h`, `linux/list.h`, `uapi/linux/btrfs_tree.h`, `ctree.h`, and `ordered-data.h`. It forward-declares Btrfs and kernel structures such as `struct btrfs_bio`, `struct btrfs_inode`, `struct btrfs_root`, `struct btrfs_path`, `struct btrfs_ordered_sum`, and `struct extent_map`.

## Integration points

`file.c` uses the file extent helpers for hole insertion/replacement, extent-map coherence, and disk size tracking. Read and write bio paths use the checksum helpers through `struct btrfs_bio` and ordered extents. Tree-log, inode, relocation, and direct-I/O code can include this header to share checksum and extent item primitives without depending on the full file operation implementation.

## Risks

The inline helpers rely on exact on-disk layout offsets for `struct btrfs_file_extent_item`; any mismatch corrupts inline extent sizing. Most exported functions require sector-aligned ranges or transaction/path ownership conventions that are enforced in the implementation with assertions and error handling. The checksum APIs also depend on `fs_info->csum_size` and `fs_info->sectorsize_bits` being used consistently when converting between bytes and checksum bytes.

## Test/build signals

Build coverage comes from any Btrfs configuration compiling `fs/btrfs/file-item.c` and users of `file-item.h`. Runtime signals include successful buffered/direct reads with checksum verification, ordered write completion with checksum insertion, hole punching and clone/reflink extent replacement, and fsck or tree-checker absence of malformed inline/file extent items.
