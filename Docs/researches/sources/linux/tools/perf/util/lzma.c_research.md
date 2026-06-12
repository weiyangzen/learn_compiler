# Research: sources/linux/tools/perf/util/lzma.c

## Purpose
`lzma.c` implements XZ/LZMA decompression support for perf compressed inputs. It streams compressed data from a file handle into an output file descriptor and detects XZ magic bytes before attempting decompression.

## Important APIs/Data Structures
- `lzma_decompress_stream_to_file()` decodes a `FILE *` input stream to an output file descriptor.
- `lzma_decompress_to_file()` opens a named input file and delegates to the stream decoder.
- `lzma_is_compressed()` checks the six-byte XZ magic signature.
- `lzma_strerror()` maps `lzma_ret` values to perf debug strings.

## Control Flow
The stream decoder initializes `lzma_stream_decoder()` with `LZMA_CONCATENATED`, then alternates between filling an input buffer with `fread()`, calling `lzma_code()`, and writing completed output buffer chunks through `writen()`. Reaching input EOF switches the action to `LZMA_FINISH`; `LZMA_STREAM_END` completes successfully. Any read, write, initialization, or decode error exits through cleanup and returns `-1`.

`lzma_decompress_to_file()` opens the path in binary mode, calls the stream routine, closes the file, and returns the decode status. `lzma_is_compressed()` opens the file, reads six bytes, closes the descriptor, and compares against the XZ magic header.

## Dependencies
- liblzma public API and `lzma.h`.
- Perf compression and debug helpers through `compress.h` and `debug.h`.
- `writen()` from `internal/lib.h`.
- POSIX file and descriptor APIs.

## Integration Points
- Used by perf compression handling to unpack `.xz` data into a temporary or target output descriptor.
- Complements other compression backends behind the `compress.h` interface.

## Risks
- `lzma_is_compressed()` only detects XZ container magic, not every possible raw LZMA stream.
- `lzma_decompress_stream_to_file()` assumes the output descriptor remains valid and writable for the full stream.
- The decoder uses fixed 8192-byte buffers; performance depends on repeated read/decode/write loops rather than mmap.
- Error details are debug-level only, so callers may only see a generic failure.

## Test/Build Signals
- Builds require liblzma headers and library when this file is enabled.
- Tests should cover valid XZ input, concatenated streams, truncated/corrupt input, read errors, and short magic-header files.
- Output verification should compare decompressed bytes and ensure partial writes are handled by `writen()`.
