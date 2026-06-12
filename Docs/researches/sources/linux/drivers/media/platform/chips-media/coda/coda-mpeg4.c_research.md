# Research: sources/linux/drivers/media/platform/chips-media/coda/coda-mpeg4.c

## Purpose

`coda-mpeg4.c` provides MPEG-4 helper functions for the CODA encode/decode path. It maps MPEG-4 profile/level IDC values to V4L2 controls and detects visual object sequence/object headers at the start of compressed buffers for decoder startup padding.

## Important APIs/Data Structures

- `coda_mpeg4_profile(int profile_idc)` maps IDs 0, 15, 2, 1, and 11 to V4L2 simple, advanced simple, core, simple scalable, and advanced coding efficiency profiles.
- `coda_mpeg4_level(int level_idc)` maps levels 0 through 5 to V4L2 MPEG-4 levels 0 through 5.
- `coda_mpeg4_parse_headers(struct coda_ctx *ctx, u8 *buf, u32 size)` recognizes a visual object sequence start (`00 00 01 b0`) followed by a visual object start at offset 5 (`00 00 01 b5`) and a following start-code prefix at offsets 30, 31, or 32.

## Control Flow

The profile and level helpers return V4L2 menu values or `-EINVAL` for unsupported IDs. Header parsing rejects buffers shorter than 30 bytes, buffers without the VOS start code, and buffers without the VO start code at the expected offset. It then returns a detected header size of 30, 31, or 32 bytes if the buffer ends there or if a new start-code prefix begins immediately after that size. Otherwise it returns zero.

## Dependencies

The file depends on `linux/kernel.h`, `linux/videodev2.h`, and `coda.h`. The parser's `ctx` parameter is unused but matches the interface expected by `coda-bit.c`.

## Integration Points

`coda-common.c` exposes parsed MPEG-4 profile/level values through `coda_update_profile_level_ctrls()`. `coda-bit.c` uses `coda_mpeg4_parse_headers()` during initial bitstream queueing so small first MPEG-4 buffers can have their headers repeated up to CODA's minimum decoder fetch size. The BIT encoder in `coda-bit.c` also emits MPEG-4 VOS/VIS/VOL headers during `coda_start_encoding()`.

## Risks

- The parser only detects streams that begin directly with VOS/VO headers in a small set of expected sizes.
- No deeper MPEG-4 syntax validation is performed, so malformed but prefix-matching data may be treated as repeatable startup header data.
- Profile support is limited to values explicitly present in the switch; newer or unusual profiles return `-EINVAL`.

## Test/Build Signals

Build validation is successful compilation with V4L2 MPEG-4 enum values. Runtime signals include correct read-only MPEG-4 profile/level controls after decode sequence init and reliable startup of MPEG-4 decode streams whose first buffer is shorter than 512 bytes but starts with a recognized VOS/VO header.
