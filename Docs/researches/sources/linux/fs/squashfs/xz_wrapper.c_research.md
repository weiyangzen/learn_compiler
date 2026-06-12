# Research: sources/linux/fs/squashfs/xz_wrapper.c

## Purpose
Implements the SquashFS XZ decompressor wrapper, including dictionary-size option parsing and streaming decompression to page actors.

## Important APIs/Data Structures
- `struct squashfs_xz` owns an `xz_dec` state and `xz_buf`.
- `struct disk_comp_opts` is the on-disk compressor-options format.
- `struct comp_opts` carries the selected dictionary size.
- `squashfs_xz_comp_ops` advertises XZ support with `alloc_buffer = 1`.

## Control Flow
Option parsing allocates `comp_opts`, validates optional dictionary size as an accepted XZ form, or defaults to max(block size, metadata size). Init preallocates an XZ decoder with that dictionary. Decompression resets the decoder, feeds BIO segments as input, requests actor pages as output fills, runs until `XZ_STREAM_END`, and returns bytes produced.

## Dependencies
Depends on kernel XZ library, BIO iteration, bit operations, page actors, and compressor option setup in `decompressor.c`. Compiled under `CONFIG_SQUASHFS_XZ`.

## Integration Points
Selected by compression ID `XZ_COMPRESSION`. Direct page-cache mode relies on `alloc_buffer=1` because XZ streaming may need a valid temporary output buffer when a page-cache page is unavailable.

## Risks
Invalid dictionary options reject the image. Missing output pages or stream errors become `-EIO`. The decompressor must reach `XZ_STREAM_END`; running out of BIO data early is corruption.

## Test/Build Signals
Mount/read XZ images with default and explicit dictionary options. Direct read mode and readahead should be tested because this wrapper streams directly into actors.
