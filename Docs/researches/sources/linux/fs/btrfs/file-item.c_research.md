# Research: sources/linux/fs/btrfs/file-item.c

## Purpose

`file-item.c` implements Btrfs file extent item helpers and checksum tree management. It maintains per-inode knowledge of which file ranges have extent items, inserts explicit hole extents when needed, looks up file extent items, looks up and mutates checksum items, computes bio checksums for writes, and converts on-disk file extent items into in-memory extent maps.

## Important APIs/data structures

- `struct btrfs_inode` fields used here include `lock`, `disk_i_size`, `file_extent_tree`, `io_tree`, and `root`.
- `struct btrfs_path`, `struct extent_buffer`, `struct btrfs_key`, `struct btrfs_file_extent_item`, and `struct btrfs_csum_item` are the primary btree access objects.
- `struct btrfs_ordered_sum` stores logical ranges and checksum bytes attached to ordered extents.
- `struct btrfs_bio` carries read checksum buffers (`csum`, `csum_inline`) and write checksum state (`sums`, `csum_work`, `csum_done`).
- Public functions implemented here include `btrfs_inode_safe_disk_i_size_write()`, `btrfs_inode_set_file_extent_range()`, `btrfs_inode_clear_file_extent_range()`, `btrfs_insert_hole_extent()`, `btrfs_lookup_file_extent()`, `btrfs_lookup_bio_sums()`, `btrfs_lookup_csums_list()`, `btrfs_lookup_csums_bitmap()`, `btrfs_csum_one_bio()`, `btrfs_alloc_dummy_sum()`, `btrfs_del_csums()`, `btrfs_insert_data_csums()`, `btrfs_extent_item_to_extent_map()`, and `btrfs_file_extent_end()`.

## Control flow

Inode range tracking is simple: `btrfs_inode_set_file_extent_range()` and `btrfs_inode_clear_file_extent_range()` no-op when there is no `file_extent_tree`, otherwise they set or clear `EXTENT_DIRTY` bits over sector-aligned ranges. `btrfs_inode_safe_disk_i_size_write()` locks the inode, uses either `i_size_read()` or a truncate-supplied size, and clamps `disk_i_size` to the first contiguous dirty file-extent range unless the inode does not track extents.

Checksum read lookup starts in `btrfs_lookup_bio_sums()`. It rejects nodatasum cases, allocates inline or heap checksum storage, optionally searches the commit root under `commit_root_sem`, and loops through the bio by sector. Each iteration calls `search_csum_tree()`, which reuses a current path if the item covers the target bytenr or searches the appropriate csum root with `btrfs_lookup_csum()`. Missing checksums are zero-filled, warning for normal data and marking `EXTENT_NODATASUM` for data relocation.

Checksum range lookup is offered in two forms. `btrfs_lookup_csums_list()` walks csum items overlapping `[start, end]`, optionally allocates `btrfs_ordered_sum` chunks capped by `max_ordered_sum_bytes()`, and appends them to a caller list. `btrfs_lookup_csums_bitmap()` performs the same btree walk but writes checksum bytes into a caller buffer and sets one bitmap bit per sector found.

Write checksum calculation starts with `btrfs_csum_one_bio()`, which allocates a `btrfs_ordered_sum`, attaches it to the ordered extent, and either runs `csum_one_bio()` immediately or schedules `csum_one_bio_work()`. `csum_one_bio()` iterates physical pages from the bio and calls `btrfs_calculate_block_csum_pages()` once per filesystem block. `btrfs_alloc_dummy_sum()` handles zoned nodatasum I/O by attaching a checksum-less ordered sum that records logical placement.

Checksum deletion in `btrfs_del_csums()` searches backward from the end of the target range, deletes whole csum items in batches, truncates partial overlap with `truncate_one_csum()`, and splits an item if the deletion range lies in its middle. Checksum insertion in `btrfs_insert_data_csums()` repeatedly looks for an adjacent/existing csum item, extends it when possible, or inserts a new item sized to avoid the next item and maximum leaf limits, then writes checksum bytes from the ordered sum until all bytes are consumed.

File extent helpers include `btrfs_insert_hole_extent()`, which inserts a regular extent item with zero disk bytenr and zero disk length, and `btrfs_lookup_file_extent()`, which wraps `btrfs_search_slot()` for `BTRFS_EXTENT_DATA_KEY`. `btrfs_extent_item_to_extent_map()` handles regular, prealloc, hole, compressed, and inline extents and fills `struct extent_map` fields and flags. `btrfs_file_extent_end()` returns the logical end, using one sectorsize for inline extents.

## Dependencies

This file includes kernel bio/page allocation headers plus Btrfs headers `messages.h`, `ctree.h`, `disk-io.h`, `transaction.h`, `bio.h`, `compression.h`, `fs.h`, `accessors.h`, `file-item.h`, and `volumes.h`. It depends heavily on btree item accessors, transaction-aware item insertion/deletion/splitting, extent-state trees, ordered extents, checksum root selection, workqueue primitives, and filesystem size/checksum fields.

## Integration points

`file.c` calls the extent tracking and hole/extent helpers while dropping, replacing, punching, preallocating, and updating inode sizes. Read I/O integrates through `btrfs_lookup_bio_sums()`, while writeback integrates through `btrfs_csum_one_bio()`, ordered sums, and later `btrfs_insert_data_csums()`. Tree logging can insert checksums into the log tree and has special handling in `btrfs_insert_data_csums()` to avoid extending into an existing next checksum item. Relocation uses missing-read-checksum behavior to mark relocated nodatasum ranges.

## Risks

Most functions assume sector-aligned logical ranges and checksum sizes; violating alignment breaks byte-to-checksum conversions. Checksum item mutation is sensitive to path lifetime and concurrent btree COW; the code avoids dropping paths when splitting middle overlaps because the item could change. Missing checksums are tolerated for data relocation but warned elsewhere, so false missing checksums can mask integrity issues in relocation or create noisy warnings for normal files. Extent-map conversion must preserve compression/prealloc/hole semantics or later reads, seeks, and fsync logging can observe incorrect layout. `disk_i_size` clamping depends on `file_extent_tree` accurately reflecting inserted and cleared extent ranges.

## Test/build signals

Build signals are successful compilation of Btrfs with checksum and file extent support. Runtime signals include clean read checksum verification, successful ordered extent completion with checksum insertion, no csum holes for checksummed files, correct hole punching/truncate behavior, successful fsync/log replay after checksum logging, and absence of tree-checker reports for invalid file extent or csum items. Error-path signals include `-ENOMEM`, `-EUCLEAN` for missing csum roots, transaction aborts on failed metadata mutation, and warnings for unexpected checksum holes.
