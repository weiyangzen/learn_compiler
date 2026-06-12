# Research: sources/linux/fs/squashfs/lzo_wrapper.c

## Purpose
Implements the SquashFS LZO decompressor wrapper. It adapts BIO input and page-actor output to the kernel LZO decompression API.

## Important APIs/Data Structures
- `struct squashfs_lzo` owns vmalloc input and output buffers.
- `lzo_init()`, `lzo_free()`, and `lzo_uncompress()` implement the decompressor callbacks.
- `squashfs_lzo_comp_ops` advertises compression id `LZO_COMPRESSION`.

## Control Flow
Stream initialization allocates intermediate buffers sized to the max of block size and metadata size. Decompression copies compressed BIO bytes into the input buffer, calls `lzo1x_decompress_safe()`, and copies the produced bytes to page actor destinations.

## Dependencies
Depends on kernel LZO library, vmalloc allocation, BIO iteration, and page actor callbacks. Compiled under `CONFIG_SQUASHFS_LZO`.

## Integration Points
`decompressor.c` selects this ops object for on-disk LZO compression IDs. Decompressor thread models own one or more instances of the LZO stream.

## Risks
Intermediate allocation failure prevents stream setup. The wrapper has no compressor-specific option parser, so it depends on generic setup not requiring one. Any LZO error returns `-EIO`.

## Test/Build Signals
Build with LZO enabled and verify LZO-compressed images read metadata, fragments, and file data. Corruption tests should trigger clean read failures.
