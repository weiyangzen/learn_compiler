# Research: sources/linux/fs/squashfs/lz4_wrapper.c

## Purpose
Implements the SquashFS LZ4 decompressor wrapper. It validates LZ4 compression options, allocates intermediate buffers, and exposes algorithm callbacks through `squashfs_lz4_comp_ops`.

## Important APIs/Data Structures
- `struct lz4_comp_opts` stores on-disk version/flags.
- `struct squashfs_lz4` owns vmalloc input and output buffers.
- `lz4_comp_opts()` requires the legacy LZ4 format version.
- `lz4_uncompress()` calls `LZ4_decompress_safe()`.

## Control Flow
Mount option parsing validates that LZ4 options exist and version is `LZ4_LEGACY`. Stream init allocates input/output buffers sized to the maximum of filesystem block size and metadata size. Decompression copies BIO segments into the input buffer, decompresses to the output buffer, then copies output into the page actor pages.

## Dependencies
Depends on kernel LZ4 library, vmalloc, BIO iteration, and `page_actor`. Compiled only under `CONFIG_SQUASHFS_LZ4`.

## Integration Points
Registered in `decompressor.c` via the external `squashfs_lz4_comp_ops` symbol. Used by any decompressor thread model chosen by `super.c`.

## Risks
LZ4 requires full intermediate input/output buffers, so allocation failures prevent mount or stream creation. Wrong option length/version rejects the image. Output larger than actor length makes `LZ4_decompress_safe()` fail.

## Test/Build Signals
Build with `CONFIG_SQUASHFS_LZ4` and mount/read LZ4 SquashFS images. Corrupt compressed data should return `-EIO` and log decompression failure through the thread layer.
