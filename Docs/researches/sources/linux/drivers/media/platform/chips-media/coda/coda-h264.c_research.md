# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-h264.c

## Purpose

`coda-h264.c` provides H.264 helper routines for CODA encode/decode paths. It parses SPS profile/level bytes, maps H.264 profile and level IDC values to V4L2 menu enums, generates filler NAL padding, and rewrites SPS frame-cropping fields for encoders whose firmware cannot emit the required crop parameters directly.

## Important APIs/Data Structures

- `coda_sps_parse_profile()` scans a queued H.264 buffer for an SPS NAL and stores `h264_profile_idc` and `h264_level_idc` in `ctx->params`.
- `coda_h264_filler_nal()` creates a filler NAL with start code, filler type, `0xff` payload, and rbsp stop bit.
- `coda_h264_padding()` calculates the filler NAL size required to align H.264 headers to an 8-byte boundary.
- `coda_h264_profile()` and `coda_h264_level()` translate stream IDC values into V4L2 H.264 profile/level enums.
- Internal `struct rbsp` plus `rbsp_read_bit[s]()`, `rbsp_write_bit[s]()`, `rbsp_read_uev()`, `rbsp_write_uev()`, and `rbsp_read_sev()` implement minimal Exp-Golomb/RBSP parsing and writing.
- `coda_h264_sps_fixup()` rewrites the SPS cropping section based on visible width/height.

## Control Flow

Profile parsing starts at the mapped VB2 plane, repeatedly finds a `0x00000001` NAL start code, and stops at NAL type 7. It then reads profile from `buf[0]` and level from `buf[2]` immediately after the NAL header.

Padding helpers are used by the encoder after H.264 SPS/PPS header generation. If header length is not already aligned to 8 bytes, `coda_h264_padding()` indexes `coda_filler_size[]` and asks `coda_h264_filler_nal()` to generate a suitable filler NAL.

`coda_h264_sps_fixup()` skips the NAL header, walks the SPS RBSP up to `frame_cropping_flag`, rejects profiles with unimplemented extended SPS fields and SPS data with VUI parameters, calculates right/bottom crop from macroblock alignment, rewinds to the saved crop flag position, writes crop-left/right/top/bottom Exp-Golomb values, writes `vui_parameters_present_flag` as zero, appends a trailing bit, and returns the new RBSP size.

## Dependencies

The file depends on kernel string helpers, `videodev2.h` V4L2 enum values, and `coda.h` for `struct coda_ctx`, VB2 declarations, and context parameter storage. It is intentionally self-contained for RBSP bit operations and does not use a generic H.264 parser.

## Integration Points

`coda-common.c` calls `coda_sps_parse_profile()` during BIT decoder queueing and then `coda_update_profile_level_ctrls()` to expose parsed stream profile/level controls. `coda-bit.c` uses `coda_h264_filler_nal()` to pad small decoder bitstreams, `coda_h264_padding()` when preparing H.264 encoder headers, `coda_h264_sps_fixup()` for non-CODA960 non-macroblock-aligned encoder dimensions, and `coda_h264_profile()` to decide decode reorder behavior.

## Risks

- `coda_sps_parse_profile()` assumes enough bytes after the SPS NAL header for profile and level fields; malformed buffers can return `-EINVAL` only when no SPS start is found.
- SPS fixup explicitly rejects high/extended profiles with extra syntax and any VUI parameters, limiting its valid input set.
- RBSP editing does not perform emulation-prevention byte insertion; it operates on the buffer as provided by the CODA header generator.
- Incorrect filler sizing would shift encoded frame payload starts and can create streams rejected by downstream decoders.

## Test/Build Signals

Build validation is compilation with V4L2 and VB2 headers. Runtime signals include correct parsed H.264 profile/level controls on decoder queueing, successful H.264 encoding with visible dimensions not divisible by 16, decodable SPS/PPS plus filler output on first/forced IDR frames, and no regressions in reorder enablement for baseline versus non-baseline streams.
