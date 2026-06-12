# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.c

## Purpose
Translates QAT LZ4S-style compressed output into a Zstd sequence-and-literal representation so the driver can emit a Zstd stream from hardware-produced LZ4S blocks.

## Important APIs/data structures
Exports `qat_alg_dec_lz4s()`. Internally it uses `emit_delimiter()` and works with `ZSTD_Sequence` arrays, a literal scratch buffer, and constants describing the LZ4S token format and the maximum Zstd block size.

## Control flow
`qat_alg_dec_lz4s()` walks the LZ4S byte stream token by token, decodes literal lengths and match lengths, copies literal bytes into a dedicated buffer, emits sequence records with offsets and match lengths, and inserts explicit delimiter sequences whenever the current decompressed block would exceed `ZSTD_BLOCKSIZE_MAX`. Trailing literal-only regions are merged with historical literals when needed. Sequence-array overflow returns `-EOVERFLOW`.

## Dependencies
Depends on kernel Zstd headers, unaligned access helpers, and basic string/memory primitives.

## Integration points
Used only by the LZ4S-backed Zstd completion path in `qat_comp_algs.c`, where the produced sequences and literals are handed to `zstd_compress_sequences_and_literals()`.

## Risks
This is protocol-translation logic rather than plain parsing, so off-by-one errors would corrupt output streams rather than merely fail requests. It also assumes the caller sized the sequence and literal buffers according to worst-case limits; otherwise overflow is detected only at runtime.

## Test/build signals
Build signals are simple. Runtime signals include successful Zstd recompression of hardware LZ4S output, correct handling of block-size boundaries, and no `sequence overflow` debug messages for valid inputs.
