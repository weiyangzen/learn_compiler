# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-mpeg2.c

## Purpose

`coda-mpeg2.c` provides MPEG-2 helper functions for the CODA decoder path. It maps MPEG-2 profile/level IDC values to V4L2 controls and detects whether a compressed buffer begins with a sequence header plus extension header so the BIT decoder can pad small startup buffers safely.

## Important APIs/Data Structures

- `coda_mpeg2_profile(int profile_idc)` maps MPEG-2 profile IDs 5, 4, 3, 2, and 1 to V4L2 simple, main, SNR scalable, spatially scalable, and high profile values.
- `coda_mpeg2_level(int level_idc)` maps level IDs 10, 8, 6, and 4 to V4L2 low, main, high-1440, and high levels.
- `coda_mpeg2_parse_headers(struct coda_ctx *ctx, u8 *buf, u32 size)` checks for `00 00 01 b3` sequence header start and `00 00 01 b5` extension header start with or without a 64-byte quantization matrix.

## Control Flow

The profile and level helpers are simple switch statements that return `-EINVAL` for unknown values. Header parsing first rejects buffers shorter than the minimum 22-byte sequence-plus-extension case or missing the sequence-header start code. It then recognizes two layouts: a 22-byte header where the extension starts at offset 12, or an 86-byte header where a quantization matrix shifts the extension start to offset 76. In both cases it also accepts larger buffers if the next start-code prefix follows the detected header. The return value is the detected header size, or zero when no recognized header is found.

## Dependencies

The file depends on `linux/kernel.h`, `linux/videodev2.h`, and `coda.h` for type declarations and V4L2 enum values. The `ctx` argument is not used directly by the parser, but keeps the signature aligned with other codec header parsers.

## Integration Points

`coda-common.c` uses the profile/level mapping through `coda_update_profile_level_ctrls()` when decoder sequence initialization reports MPEG-2 profile and level. `coda-bit.c` calls `coda_mpeg2_parse_headers()` from `coda_buffer_parse_headers()` while queuing the first compressed decoder buffer; if the first buffer is smaller than 512 bytes, the detected header can be repeated to satisfy CODA startup fetch requirements.

## Risks

- Header detection is intentionally narrow and only covers buffers that start at the MPEG-2 sequence header. Streams with container padding or non-sequence leading data return zero.
- Only 8-bit byte layout checks are performed; the parser does not validate MPEG-2 syntax beyond expected start-code offsets.
- Unknown profile/level values expand no controls unless handled by the caller's warning path.

## Test/Build Signals

Build validation is successful compilation with V4L2 MPEG-2 enum availability. Runtime signals include correct profile/level controls for decoded MPEG-2 streams and reliable decoder sequence initialization for small initial MPEG-2 buffers with and without quantization matrices.
