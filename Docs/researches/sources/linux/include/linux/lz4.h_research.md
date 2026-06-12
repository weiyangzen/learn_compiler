# Research: sources/linux/include/linux/lz4.h

## Purpose
Declares the kernel LZ4 compression/decompression interface, including default, fast, high-compression, streaming, dictionary, and in-place sizing helpers.

## Important APIs/Data Structures
Constants include `LZ4_MEMORY_USAGE`, `LZ4_MAX_INPUT_SIZE`, `LZ4_COMPRESSBOUND`, acceleration defaults, HC compression levels, stream sizes, `LZ4_MEM_COMPRESS`, and `LZ4HC_MEM_COMPRESS`. State types are `LZ4_stream_t`, `LZ4_streamHC_t`, and `LZ4_streamDecode_t` with internal layouts. APIs include `LZ4_compress_default`, `LZ4_compress_fast`, `LZ4_compress_destSize`, `LZ4_decompress_fast`, safe decompression variants, HC compression and dictionary helpers, streaming compression/decompression helpers, and dictionary-based decompression.

## Control Flow
Callers allocate work memory or stream state, optionally load/reset dictionaries, compress blocks into bounded destination buffers, and decompress with either safe or fast routines. Streaming paths preserve prior block memory or save/load dictionaries when it cannot remain in place.

## Dependencies
Includes kernel types and string helpers for state initialization/copying in implementations.

## Integration Points
Used by kernel compression users such as filesystems, zram-like storage, and image or firmware paths needing LZ4. The API exposes C-level buffer contracts rather than owning allocations.

## Risks
Fast decompression is only for trusted input because it lacks malicious-stream protection. Buffer sizes must honor `LZ4_compressBound` or destination limits. Streaming dictionary memory must remain accessible and unmodified unless saved.

## Test/Build Signals
Tests should include maximum input rejection, incompressible data bound sizing, safe malformed-input failures, streaming with dictionaries/ring buffers, HC levels, and in-place margin calculations.
