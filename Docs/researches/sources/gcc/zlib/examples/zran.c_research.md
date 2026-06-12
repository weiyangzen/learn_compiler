# Research: sources/gcc/zlib/examples/zran.c

## Purpose
This example builds and consumes a random-access index for raw, zlib-wrapped, or gzip-wrapped deflate streams. It demonstrates how to checkpoint block boundaries with enough dictionary state to resume inflation near an arbitrary uncompressed offset.

## Important APIs/Data Structures
- `deflate_index_build()` scans a full stream and emits access points roughly every `span` uncompressed bytes.
- `deflate_index_extract()` seeks to the nearest prior access point and inflates forward to satisfy a byte-range request.
- `add_point()` grows the `deflate_index` list and snapshots the preceding 32 KiB window into each `point_t`.
- `point_t` and `struct deflate_index` come from `zran.h` and encode compressed offsets, bit offsets, logical output offsets, and saved dictionary bytes.
- The file optionally emulates `inflatePrime()` through `inflatePreface()` when `NOPRIME` is defined.

## Control Flow
`deflate_index_build()` lazily detects whether the input is raw deflate, zlib, or gzip, initializes inflate accordingly, and repeatedly calls `inflate(..., Z_BLOCK)` while rotating a 32 KiB output window. Whenever `strm.data_type` indicates the end of a header or a non-final block and the requested span threshold has elapsed, it stores a new access point. For concatenated gzip members, it resets inflate and continues indexing later members. `deflate_index_extract()` binary-searches the index, seeks to the chosen compressed offset, primes pending bits, restores the saved dictionary, skips output until the requested logical offset, and then inflates bytes into the caller's buffer, again handling concatenated gzip members when needed.

## Dependencies
- Standard file, memory, and limit headers.
- `zlib.h` for `inflate`, `inflateInit2`, `inflatePrime`, `inflateSetDictionary`, `inflateReset2`, and zlib status codes.
- `zran.h` for the externally visible index structures and function declarations.
- `fseeko`, `getc`, and `ungetc` are part of the file-positioning strategy during extraction.

## Integration Points
This file exposes a small reusable API through `zran.h`, so applications can build indexes once and then serve repeated random reads. It depends on block-boundary stopping via `Z_BLOCK`, dictionary restoration via `inflateSetDictionary()`, and bit-buffer restoration via `inflatePrime()` or its fallback shim. The `#ifdef TEST` `main()` makes the same source usable as both library-style example code and a standalone utility.

## Risks
- Each access point stores a full 32 KiB window, so memory grows linearly with index density.
- Correctness depends on precise tracking of compressed offsets and pending bits; off-by-one errors around `point->bits` or trailer skipping would corrupt extraction.
- The format auto-detection is heuristic at stream start, especially for distinguishing raw deflate from zlib by leading nybble, so malformed inputs can fail in non-obvious ways.

## Test/Build Signals
- The `TEST` block provides a standalone CLI that builds an index and extracts `LEN` bytes for manual verification.
- Comments document compatibility paths for zlib versions lacking `inflatePrime()`.
- The example exercises advanced public APIs rather than internal headers, making it a strong build signal for full-featured inflate support.
