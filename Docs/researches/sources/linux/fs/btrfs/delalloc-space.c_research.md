# Research: sources/linux/fs/btrfs/delalloc-space.c

## Purpose
This file implements Btrfs delayed-allocation space accounting for buffered writes, preallocation, and direct I/O. It coordinates data-space reservations, qgroup reservations, inode metadata reservations, checksum metadata estimates, and per-inode outstanding extent counts before dirty ranges become real extents.

## Important APIs and Data Structures
The public entry points are `btrfs_alloc_data_chunk_ondemand()`, `btrfs_check_data_free_space()`, `btrfs_free_reserved_data_space()`, `btrfs_free_reserved_data_space_noquota()`, `btrfs_delalloc_reserve_metadata()`, `btrfs_delalloc_release_metadata()`, `btrfs_delalloc_release_extents()`, `btrfs_delalloc_shrink_extents()`, `btrfs_delalloc_reserve_space()`, and `btrfs_delalloc_release_space()`. The main state lives in `struct btrfs_inode` fields such as `block_rsv`, `outstanding_extents`, `csum_bytes`, and inode flags, plus `struct btrfs_space_info`, `struct btrfs_block_rsv`, and `struct extent_changeset`.

## Control Flow
Data reservation aligns ranges to the filesystem sector size, reserves bytes from the data `space_info`, then reserves qgroup data for the same aligned range. Metadata reservation computes worst-case file extent and checksum item needs, reserves qgroup metadata, reserves metadata bytes, updates `outstanding_extents` and `csum_bytes` under `inode->lock`, recalculates the inode block reserve size, and finally adds bytes to the inode block reserve. Release paths unwind metadata and data reservations separately, with `qgroup_free` deciding whether preallocated qgroup metadata is freed or converted. Shrinking a reservation adjusts only the difference in counted extents and releases excess block reservation.

## Dependencies
The file depends on Btrfs block reservations, space-info reservation helpers, qgroup accounting, inode flags, checksum leaf estimation, zoned-mode handling, free-space inode special flush modes, and tracepoints for reservation visibility.

## Integration Points
Write paths call `btrfs_delalloc_reserve_space()` before marking a range delalloc and call the matching release helpers when errors, short writes, ordered extent creation, or completion reduce the reservation. Direct I/O uses the lower-level data and metadata reservation APIs when choosing COW versus NOCOW. The per-inode block reserve feeds later inode updates, file extent item insertion, and checksum item insertion.

## Risks
The accounting is sensitive to sector alignment, `outstanding_extents` balance, checksum byte balance, and qgroup conversion rules. Misordered updates can race with ordered extent completion and release reservations that were just added. Free-space inodes and active transactions use no-flush or limited-flush modes to avoid transaction deadlocks. Zoned data relocation uses a special data subgroup, so choosing the wrong `space_info` would corrupt reservation accounting.

## Test and Build Signals
Build coverage requires the Btrfs filesystem objects that provide block reservation, qgroup, and space-info helpers. Runtime signals include no reservation leaks in tracepoints, correct `-ENOSPC` or `-EDQUOT` propagation, successful buffered write and direct I/O fallback paths, stable qgroup accounting under error injection, and balanced `outstanding_extents` after ordered extent completion.
