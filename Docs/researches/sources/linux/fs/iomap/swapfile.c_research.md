# Research: sources/linux/fs/iomap/swapfile.c

## Purpose
This file validates and activates iomap-backed swapfiles. It converts filesystem extent mappings into page-aligned physical swap extents accepted by the swap subsystem.

## Important APIs and Data Structures
The exported API is `iomap_swapfile_activate`. `struct iomap_swapfile_info` accumulates contiguous physical iomaps, tracks the target `swap_info_struct`, lowest and highest physical pages, number of pages, number of extents, and source file for diagnostics. Internal helpers include `iomap_swapfile_iter`, `iomap_swapfile_add_extent`, and `iomap_swapfile_fail`.

## Control Flow
Activation first calls `vfs_fsync` so mapping metadata is committed. It then walks the whole page-aligned file with `iomap_iter` in `IOMAP_REPORT` mode. Each mapping must be mapped or unwritten, not inline, not dirty, not shared, and on the same block device as the swap area. Physically contiguous mappings are accumulated; discontinuities flush the prior accumulated iomap via `add_swap_extent`. Extents are rounded inward to page boundaries, and the first page is treated as the swap header. At the end, the final extent is emitted, the file is rejected if no usable page exists, and `pagespan`, `sis->max`, and `sis->pages` are updated.

## Dependencies
The code depends on `linux/swap.h`, iomap reporting, VFS fsync, path printing for errors, page alignment helpers, and swap subsystem `add_swap_extent`.

## Integration Points
Filesystems implementing iomap can use `iomap_swapfile_activate` as their `swap_activate` helper. It forms the contract between filesystem extent layout and the block-level swap code.

## Risks
Swap requires stable, unshared, committed, page-aligned physical blocks. Accepting dirty metadata, shared extents, holes, inline data, or secondary devices could corrupt swap I/O. Rounding can silently skip too-small extents, so empty usable coverage must be detected.

## Test and Build Signals
Swapon tests should cover sparse files, reflink/shared files, uncommitted allocations, unwritten extents, inline files, cross-device mappings, small unaligned files, and successful contiguous/discontiguous extent activation.
