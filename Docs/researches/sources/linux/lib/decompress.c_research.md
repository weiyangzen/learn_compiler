# Research: sources/linux/lib/decompress.c

## Purpose
This file detects a compressed stream format from its magic bytes and returns the matching decompressor function. It is a common front end for kernel, initramfs, and related decompression users.

## Important APIs/Data Structures
The public API is `decompress_method(const unsigned char *inbuf, long len, const char **name)`, returning a `decompress_fn`. The local `struct compress_format` stores a two-byte magic, a format name, and a decompressor pointer. The table covers gzip, bzip2, lzma, xz, lzo, lz4, and zstd, with entries compiled to `NULL` if the corresponding `CONFIG_DECOMPRESS_*` option is absent.

## Control Flow
`decompress_method()` rejects buffers shorter than two bytes, logs the first two magic bytes at debug level, scans the sentinel-terminated format table with `memcmp()`, optionally stores the matching name, and returns the decompressor pointer for that entry. If no magic matches, the sentinel yields `NULL` name and `NULL` decompressor.

## Dependencies
It depends on the generic decompressor type and per-format decompressor headers, plus init, string, type, and printk support.

## Integration Points
Callers use this function before invoking a format-specific decompressor. The per-format files in this work item provide several of the possible function targets.

## Risks
Only the first two bytes are used, so deeper validation is deferred to the selected decompressor. A recognized format can still return a `NULL` decompressor if the build configuration disabled that algorithm. Callers must handle both unknown formats and disabled support.

## Test/Build Signals
Signals include builds with each `CONFIG_DECOMPRESS_*` combination and tests that feed each recognized magic, an unknown magic, and a too-short buffer while verifying returned names and function pointers.
