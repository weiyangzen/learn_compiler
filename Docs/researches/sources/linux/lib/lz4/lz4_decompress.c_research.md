# Research: sources/linux/lib/lz4/lz4_decompress.c

## Purpose

This file implements the kernel LZ4 block decompressor, including safe decompression, partial decompression, fast output-size-driven decompression, dictionary-aware decompression, and streaming decode state management. Its central role is validating and expanding LZ4 token streams into caller-provided output buffers.

## Important APIs and Data Structures

- Exported APIs: `LZ4_decompress_safe`, `LZ4_decompress_safe_partial`, `LZ4_decompress_fast`, `LZ4_setStreamDecode`, `LZ4_decompress_safe_continue`, `LZ4_decompress_fast_continue`, `LZ4_decompress_safe_usingDict`, and `LZ4_decompress_fast_usingDict`.
- Internal engine: `LZ4_decompress_generic()` is parameterized by input-ending mode, partial/full decoding, dictionary mode, prefix base, external dictionary start, and dictionary size.
- Streaming state: `LZ4_streamDecode_t_internal` tracks `prefixSize`, `prefixEnd`, `externalDict`, and `extDictSize`.
- Decode modes: `endOnInputSize` validates compressed input length; `endOnOutputSize` is the fast mode driven by the known original size. `partial_decode` allows stopping after filling a target output range.

## Control Flow

All public decompression wrappers feed `LZ4_decompress_generic()` with different directive combinations. The generic loop reads a token, decodes literal length, copies literals, reads the match offset, decodes match length, and copies the match from either the current output prefix or an external dictionary. It has a shortcut path for common short literal and match sequences when enough input and output space remains, and a slower guarded path for extended lengths, end-of-block handling, external dictionaries, and overlapping matches.

The safe paths validate input availability, output capacity, offset reachability, integer overflow, and LZ4 end-of-block parsing constraints. The fast paths assume the caller knows the original size and return consumed input length, while safe paths return produced output length. Streaming decode updates prefix metadata after each successful block. If the next output buffer is contiguous, it uses prefix mode; otherwise it moves the old prefix into external dictionary state.

## Dependencies

The file depends on `lz4defs.h` for format constants, directive enums, `BYTE`, unaligned reads/writes, `LZ4_copy8`, `LZ4_wildCopy`, `LZ4_memcpy`, and `LZ4_memmove`. It includes kernel module, init, kernel, and unaligned headers. Public stream decode structures and LZ4 constants are provided through `<linux/lz4.h>` included by `lz4defs.h`.

## Integration Points

The decompressor consumes blocks emitted by `lz4_compress.c` and `lz4hc_compress.c`. Its exported symbols are kernel-facing APIs for normal, partial, fast, dictionary, and streaming decompression. `LZ4_setStreamDecode()` allows callers to attach a dictionary before a streaming decode sequence, and `*_usingDict()` provides direct dictionary selection for single-block callers.

## Risks

LZ4 decompression is security-sensitive because compressed input can be attacker-controlled. The main risks are input overrun, output overrun, lookbehind outside the prefix/dictionary, integer overflow in extended lengths, and invalid final-sequence parsing. The shortcut path deliberately copies fixed chunks beyond exact literal or match lengths only after proving sufficient slack. Fast mode is less defensive than safe mode and depends on a correct `originalSize`. Dictionary transitions can be incorrect if callers free or overwrite prior decoded blocks before the stream state stops referencing them.

## Test and Build Signals

Build signals are the exported decompressor symbols and `MODULE_DESCRIPTION("LZ4 decompressor")`; the code can also be built with `STATIC`, which suppresses module exports. Runtime tests should cover malformed input, empty output buffers, zero-length input, partial decode targets, short offsets, external dictionary matches that cross into the current prefix, double-dictionary streaming, fast mode consumed-byte returns, and round trips from both fast and high-compression LZ4 encoders.
