# Research: sources/linux/fs/squashfs/decompressor.h

## Purpose
Defines the algorithm-level SquashFS decompressor interface and exposes optional compressor implementations compiled by Kconfig.

## Important APIs/Data Structures
- `struct squashfs_decompressor` contains `init`, `comp_opts`, `free`, `decompress`, compression `id`, `name`, `alloc_buffer`, and `supported` fields.
- `squashfs_comp_opts()` safely calls an algorithm's option parser when present.
- External declarations expose `squashfs_xz_comp_ops`, `squashfs_lz4_comp_ops`, `squashfs_lzo_comp_ops`, `squashfs_zlib_comp_ops`, and `squashfs_zstd_comp_ops` under matching Kconfig guards.

## Control Flow
The header itself has no runtime control flow, but it fixes the call contract used by `decompressor.c`, decompressor thread implementations, and wrapper files. Algorithms are initialized once per stream and invoked for each compressed block.

## Dependencies
Includes `<linux/bio.h>` and relies on `struct squashfs_sb_info` plus `struct squashfs_page_actor` declarations from included users. Wrapper files implement the function pointers.

## Integration Points
The `alloc_buffer` flag is consumed by `page_actor.c` to decide whether missing direct page-cache pages can use a temporary page buffer. The `supported` flag is consumed by `super.c` through `decompressor.c` lookup.

## Risks
All wrappers must honor the exact BIO-offset and page-actor contract. A mismatched `alloc_buffer` value can break direct page-cache decompression for streaming algorithms. Missing Kconfig guards can create duplicate or unresolved symbol definitions.

## Test/Build Signals
Compiler type-checking catches most signature drift. Runtime validation comes from block decompression tests for every enabled algorithm, especially direct read mode where page actors can return temporary or error pointers.
