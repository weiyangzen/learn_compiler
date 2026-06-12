# Research: sources/linux/lib/zstd/common/bitstream.h

## Purpose
`bitstream.h` implements inline FSE/Zstd bitstream readers and writers. It writes bits forward into a byte buffer and reads them backward from a completed stream, matching the LIFO bit order used by FSE/Huffman entropy coding.

## Important APIs/Data Structures
- `BIT_CStream_t` tracks an output bit container, bit position, start/current/end pointers.
- `BIT_DStream_t` tracks an input bit container, consumed bits, current pointer, start, and reload limit.
- `BIT_DStream_status` reports unfinished, end-of-buffer, completed, or overflow states.
- Main APIs are `BIT_initCStream()`, `BIT_addBits()`, `BIT_addBitsFast()`, `BIT_flushBits()`, `BIT_flushBitsFast()`, `BIT_closeCStream()`, `BIT_initDStream()`, `BIT_lookBits()`, `BIT_readBits()`, `BIT_readBitsFast()`, `BIT_reloadDStream()`, `BIT_reloadDStreamFast()`, and `BIT_endOfDStream()`.

## Control Flow
The encoder initializes bounds, accumulates low bits into `bitContainer`, periodically flushes whole bytes to memory, and closes by adding a one-bit end marker. The decoder initializes from the last byte(s), uses the end marker to set `bitsConsumed`, exposes look/read operations from the high side of the container, and reloads by moving the pointer backward while protecting start-of-buffer boundaries.

## Dependencies
The header depends on `mem.h` for little-endian memory IO, `compiler.h` for `UNLIKELY()` and inline attributes, `debug.h` for assertions/logging, `error_private.h` for error codes, and `bits.h` for `ZSTD_highbit32()`.

## Integration Points
FSE and HUF compression/decompression code include this header for hot-path bit IO. `entropy_common.c` uses the same error and bit utilities when reading entropy headers.

## Risks
The fast variants require clean inputs and valid buffer position assumptions. Decode functions can return undefined values if callers request more bits than available without checking reload status. Stream closure depends on the end marker; missing or zero last byte is treated as corruption.

## Test/Build Signals
Tests should round-trip encoded bit sequences across 32-bit and 64-bit builds, tiny buffers, exact-fit buffers, missing end markers, over-read behavior, and safe vs fast reload paths. Sanitizer builds are valuable for pointer-boundary checks.
