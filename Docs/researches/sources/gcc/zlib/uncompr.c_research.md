# Research: sources/gcc/zlib/uncompr.c

## Purpose
This file implements zlib’s convenience APIs for decompressing an entire compressed buffer into a caller-provided destination buffer: `uncompress2()` and the simpler wrapper `uncompress()`. It provides a one-call interface on top of the streaming inflate engine.

## Important APIs/Data Structures
The core data structure is `z_stream`, configured with default allocators and used internally by `uncompress2()`. The main APIs are `uncompress2()`, `uncompress()`, `inflateInit()`, `inflate()`, and `inflateEnd()`. Local bookkeeping variables `len`, `left`, `max`, and the single-byte fallback buffer `buf[1]` are central to its chunking and error-detection behavior.

## Control Flow
`uncompress2()` snapshots the caller’s input length, interprets `*destLen` as the total output capacity, and substitutes a one-byte scratch buffer when the caller supplies zero destination space so incomplete-stream cases can still be detected. It initializes a `z_stream`, then loops while `inflate()` returns `Z_OK`, replenishing `avail_out` and `avail_in` in chunks capped at `uInt` size. After the loop, it adjusts `*sourceLen` by the bytes actually consumed, records `stream.total_out` back into `*destLen` when appropriate, destroys the stream, and normalizes terminal statuses so `Z_STREAM_END` becomes `Z_OK`, `Z_NEED_DICT` becomes `Z_DATA_ERROR`, and some `Z_BUF_ERROR` cases become `Z_DATA_ERROR` to represent incomplete input.

## Dependencies
This implementation depends on the public zlib stream API from `zlib.h` and on `ZLIB_INTERNAL` visibility for internal build configuration. It does not require filesystem or gzip helpers, only the inflate engine and standard C scalar behavior.

## Integration Points
`uncompress()` is part of zlib’s most commonly consumed buffer API surface and is exercised directly by `test/example.c`. It bridges application code that wants simple whole-buffer decompression with the lower-level streaming inflate implementation.

## Risks
The function assumes the caller already knows the uncompressed size or has allocated sufficient space; that requirement is outside zlib’s scope and a frequent source of caller error. The one-byte scratch-buffer path is subtle but necessary to distinguish zero-capacity output from malformed/truncated input, so maintenance changes here are easy to get wrong. Large-buffer chunking also depends on careful `uLong` to `uInt` handling.

## Test/Build Signals
The primary runtime signal is `example.c`’s successful `compress()`/`uncompress()` round trip. Additional signals are correct `*sourceLen` consumption reporting, `Z_BUF_ERROR` for too-small output buffers, and `Z_DATA_ERROR` for corrupted or incomplete zlib streams.
