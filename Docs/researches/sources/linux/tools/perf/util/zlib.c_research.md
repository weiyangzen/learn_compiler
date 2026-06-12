# Research: sources/linux/tools/perf/util/zlib.c

## Purpose

`zlib.c` provides gzip-specific decompression and file type detection for perf compression utilities.

## Important APIs and Data Structures

The public functions are `gzip_decompress_to_file()` and `gzip_is_compressed()`. The decompressor uses a `z_stream`, a 16 KiB stack buffer, `inflateInit2(16 + MAX_WBITS)` for gzip headers, and `writen()` for complete writes to the output file descriptor.

## Control Flow

`gzip_decompress_to_file()` opens the input, stats and mmaps it, initializes zlib, repeatedly inflates into the fixed buffer, writes each produced chunk, and unwinds through `inflateEnd()`, `munmap()`, and `close()`. `gzip_is_compressed()` reads the first two bytes and compares them with the gzip magic `1f 8b`.

## Dependencies

It depends on POSIX file APIs, `mmap()`, zlib, `internal/lib.h`, and perf's `util/compress.h` declaration contract.

## Integration Points

Perf callers use this file when reading compressed trace or data artifacts and need to expand gzip data into an existing output descriptor.

## Risks

The whole input is mmapped, so very large files and zero-length mappings need careful error handling by callers. Decompression failures collapse to `-1`, limiting diagnostics.

## Test and Build Signals

Signals include successful perf builds with zlib enabled, `gzip_is_compressed()` recognizing valid and invalid magic bytes, and round-trip decompression of gzip files into byte-identical output.
