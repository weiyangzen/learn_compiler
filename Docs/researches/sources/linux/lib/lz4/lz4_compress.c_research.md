# Research: sources/linux/lib/lz4/lz4_compress.c

## Purpose

This file implements the kernel LZ4 fast compressor, including one-shot compression, destination-size-limited compression, and streaming compression with dictionaries. It is the normal-speed counterpart to `lz4hc_compress.c`: it favors hash-table lookup speed and bounded parsing complexity over optimal match selection.

## Important APIs and Data Structures

- Exported APIs: `LZ4_compress_fast`, `LZ4_compress_default`, `LZ4_compress_destSize`, `LZ4_loadDict`, `LZ4_saveDict`, and `LZ4_compress_fast_continue`.
- Internal engine: `LZ4_compress_generic()` handles most compression modes through compile-time directives for output limiting, hash table representation, dictionary mode, dictionary size issue handling, and acceleration.
- Destination-size engine: `LZ4_compress_destSize_generic()` compresses as much input as fits into a target output buffer and updates `*srcSizePtr` with consumed input.
- Streaming state: `LZ4_stream_t_internal` is accessed through `LZ4_stream_t`, using `hashTable`, `dictionary`, `dictSize`, `currentOffset`, and `initCheck`.
- Hash table modes: `byU16` for small inputs under the 64 KiB limit, `byU32` for indexed offsets, and `byPtr` for pointer tables on non-64-bit builds.

## Control Flow

One-shot compression enters through `LZ4_compress_default()` or `LZ4_compress_fast()`, then `LZ4_compress_fast_extState()` resets the stream and chooses `byU16` or the architecture table mode. `LZ4_compress_generic()` initializes source limits, validates input size, seeds the first hash entry, then runs a skip-search loop that hashes candidate positions, retrieves a prior match, and advances faster as misses accumulate according to the acceleration value. When a match is found, it backs up over equal preceding bytes, emits literals, writes a 16-bit offset, counts and emits the match length, opportunistically checks for an immediate next match, and finishes by encoding the last literal run.

`LZ4_compress_destSize()` follows the same broad parser shape but stops based on output budget. If output space is sufficient for `LZ4_COMPRESSBOUND()`, it delegates to the normal fast path; otherwise it trims the final literal run or match description so the output exactly fits.

Streaming compression uses `LZ4_loadDict()` to seed the hash table from up to the last 64 KiB of a dictionary, `LZ4_saveDict()` to copy the trailing dictionary bytes into a safe buffer, and `LZ4_compress_fast_continue()` to select prefix or external-dictionary mode depending on whether the new source follows the previous dictionary in memory.

## Dependencies

The implementation depends directly on `lz4defs.h` for byte types, LZ4 format constants, unaligned memory helpers, match counting, directive enums, and wild-copy helpers. It also includes kernel headers for module export, basic kernel helpers, and unaligned access. Public state structures, constants such as `LZ4_COMPRESSBOUND`, `LZ4_MAX_INPUT_SIZE`, `LZ4_ACCELERATION_DEFAULT`, `LZ4_DISTANCE_MAX`, and hash table sizing come from `<linux/lz4.h>` through `lz4defs.h`.

## Integration Points

The file exports symbols consumed by kernel users of LZ4 compression. It integrates with the LZ4 decompressor by producing standard LZ4 block sequences: literal length token, literals, 16-bit offset, match length extension bytes, and final literals. The streaming functions share state layout with callers that allocate `LZ4_stream_t` work memory and with dictionary-aware decompression paths that expect a 64 KiB history window.

## Risks

The compressor relies on careful pointer arithmetic around `mflimit`, `matchlimit`, and output limits; off-by-one changes can create out-of-bounds reads or malformed blocks. `LZ4_wildCopy()` can intentionally over-copy within guarded regions, so callers and limit checks must preserve the spare-space assumptions. Streaming mode is sensitive to dictionary overlap, `currentOffset` renormalization, and the distinction between prefix and external dictionaries. The `byU16` path must only be selected below `LZ4_64Klimit`, or offset truncation can corrupt matches.

## Test and Build Signals

Build signals are the exported compressor symbols and `MODULE_DESCRIPTION("LZ4 compressor")`. Compile coverage should include both 32-bit and 64-bit table choices, because `LZ4_ARCH64` changes the table mode. Runtime test signals should include round trips with `LZ4_decompress_safe`, incompressible inputs, very small inputs, inputs near `LZ4_MAX_INPUT_SIZE`, destination-size-limited compression, acceleration values below one, and streaming cases with prefix, external dictionary, saved dictionary, and overlapping source/dictionary buffers.
