# Research: sources/linux/drivers/media/test-drivers/vicodec/codec-fwht.c

## Purpose

This file implements the raw FWHT codec used by vicodec. It transforms 8x8 macroblocks, quantizes coefficients, run-length encodes compressed planes, selects intra/inter blocks, and decodes the resulting stream back into raw frame planes.

## Important APIs/Data Structures

- Public functions are `fwht_encode_frame()` and `fwht_decode_frame()`.
- `struct fwht_raw_frame`, `struct fwht_cframe`, and frame flags from `codec-fwht.h` carry raw planes, RLC buffers, quantization state, and encoded/unencoded decisions.
- Internal RLC constants include `PFRAME_BIT`, `DUPS_MASK`, `OVERFLOW_BIT`, `PBLOCK`, `IBLOCK`, and `ALL_ZEROS`.
- Transform helpers include `fwht()`, `fwht16()`, and `ifwht()`.
- Quantization/dequantization is split between intra and inter helpers.

## Control Flow

- Encoding runs per plane through `encode_plane()`, which walks 8x8 blocks, chooses intra or delta coding through `decide_blocktype()`, transforms/quantizes coefficients, and emits RLC data.
- If compression is larger than raw plane data, a plane is marked unencoded and copied directly rather than kept as RLC.
- `fwht_encode_frame()` coordinates luma/chroma/alpha planes, decides frame flags, handles I/P GOP behavior, and updates the compressed size.
- Decoding runs through `decode_plane()`, which either copies unencoded plane data or decodes macroblock RLC via `derlc()`, dequantizes, inverse-transforms, and applies reference deltas for P blocks.
- `fwht_decode_frame()` coordinates all advertised components and returns false on malformed input or plane decode failure.

## Dependencies

- Kernel string and math helpers plus V4L2 pixel/flag definitions.
- Format declarations from `codec-fwht.h`.
- The caller is responsible for validating compressed-frame headers and providing correctly sized buffers.

## Integration Points

- `codec-v4l2-fwht.c` prepares `fwht_raw_frame` layouts for V4L2 pixel formats and calls this file's public encode/decode functions.
- `vicodec-core.c` reaches this implementation indirectly through the V4L2 wrapper during mem2mem jobs.

## Risks

- Buffer sizing is critical: RLC output must fit the caller-provided compressed buffer, while uncompressed fallback assumes raw plane sizes are correct.
- P-frame decoding depends on a valid reference frame; missing or stale references cause invalid reconstruction.
- Transform, quantization, and RLC code are tightly coupled to 8x8 block assumptions and chroma rounding.
- Malformed compressed input can hit many validation paths; fuzzing should focus on RLC length, duplicate-block counts, and unencoded-plane flags.

## Test/Build Signals

- Build signal is successful linkage into the `vicodec` module with no unresolved `fwht_*` symbols.
- Runtime signal is V4L2 mem2mem encode/decode success across planar, semi-planar, packed, RGB/HSV, alpha, and greyscale formats.
- Regression tests should compare decoded output tolerance across I-frame and P-frame sequences and verify uncompressed-plane fallback.
