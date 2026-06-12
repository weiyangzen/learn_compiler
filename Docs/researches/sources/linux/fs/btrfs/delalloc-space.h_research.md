# Research: sources/linux/fs/btrfs/delalloc-space.h

## Purpose
This header declares the delayed-allocation space reservation interface used by Btrfs write and direct I/O paths. It exposes data reservation, metadata reservation, combined delalloc reservation, and release helpers without exposing the internal accounting implementation.

## Important APIs and Data Structures
The header forward-declares `struct extent_changeset`, `struct btrfs_inode`, and `struct btrfs_fs_info`. Its APIs include `btrfs_check_data_free_space()` for data and qgroup range reservation, `btrfs_delalloc_reserve_metadata()` for inode metadata reservation, `btrfs_delalloc_reserve_space()` for combined data and metadata reservation, and matching release functions such as `btrfs_free_reserved_data_space()` and `btrfs_delalloc_release_space()`.

## Control Flow
Callers typically reserve data first, then metadata, and keep an `extent_changeset` that records the accurately reserved qgroup ranges. If metadata reservation fails after data reservation, callers use the exposed release helpers to unwind both data-space and qgroup state. Later stages release temporary extent counts with `btrfs_delalloc_release_extents()` or shrink them with `btrfs_delalloc_shrink_extents()`.

## Dependencies
The interface depends on Linux integer types and Btrfs inode definitions supplied by implementation users. It also relies on the `extent_changeset` abstraction for qgroup range tracking.

## Integration Points
Buffered write code, direct I/O code, ordered extent setup, and error cleanup paths include this header to reserve and release delalloc space. The header is also part of the contract between write preparation and later extent insertion/completion logic.

## Risks
The API requires callers to pair reservation and release calls with the same logical range and to retain the `extent_changeset` until release. Mixing noquota and qgroup-aware release helpers can produce inaccurate qgroup accounting. Passing unaligned lengths is accepted by some helpers but not by the noquota release path, so callers need to respect the documented expectations.

## Test and Build Signals
Build signals are unresolved-symbol failures from Btrfs write, direct I/O, or ordered-data code if the declarations drift from the implementation. Runtime signals include balanced data and metadata reservations after write error paths, direct I/O short writes, and qgroup quota stress tests.
