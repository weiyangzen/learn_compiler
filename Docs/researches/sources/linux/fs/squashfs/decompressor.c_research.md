# Research: sources/linux/fs/squashfs/decompressor.c

## Purpose
Implements the SquashFS decompressor registry and setup glue. It maps on-disk compression IDs to compiled compressor implementations, reads optional compressor-specific mount data, and creates the decompressor stream through the selected thread model.

## Important APIs/Data Structures
- `squashfs_lookup_decompressor(int id)` searches the static decompressor table.
- `squashfs_decompressor_setup()` reads compressor options and calls `msblk->thread_ops->create()`.
- Stub `squashfs_decompressor` entries represent unsupported algorithms when wrappers are not compiled.
- `get_comp_opts()` reads the compressor-options metadata block when `SQUASHFS_COMP_OPTS(flags)` is set.

## Control Flow
Mount code calls `squashfs_lookup_decompressor()` after reading the superblock. If supported, `squashfs_decompressor_setup()` optionally reads options just after the superblock, lets the algorithm parse them via `squashfs_comp_opts()`, and asks the configured thread implementation to create streams.

## Dependencies
Depends on `decompressor.h`, `squashfs_read_data()`, `page_actor`, and algorithm ops supplied by wrapper files or local unsupported stubs. The chosen thread ops are initialized in `super.c` from Kconfig or mount options.

## Integration Points
`super.c` uses this file during mount validation and stream setup. `block.c` later calls the selected thread ops, which call the algorithm-specific `.decompress` function from the decompressor object selected here.

## Risks
If compressor options are malformed or missing for an algorithm that requires them, mount fails. Unsupported stubs must report `supported = 0` so `super.c` rejects incompatible images before I/O. Ownership of `comp_opts` differs by success/failure path and thread implementation.

## Test/Build Signals
Mount images using each enabled compressor and verify unsupported compressors produce a clear mount error. Corrupted compressor options should fail during mount rather than later during file reads.
