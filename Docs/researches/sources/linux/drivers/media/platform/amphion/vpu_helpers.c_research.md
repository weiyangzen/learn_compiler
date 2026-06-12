# Research: sources/linux/drivers/media/platform/amphion/vpu_helpers.c

## Purpose

This file provides shared utility functions for Amphion encoder/decoder front ends and debug code. It handles format lookup and validation, dimension clamping, plane-size calculation, circular stream-buffer copy/memset/space accounting, volatile controls, start-code detection, ID mapping, debug names, and codec profile/level translation.

## Important APIs/Data Structures

- Format helpers: `vpu_helper_check_type()`, `vpu_helper_find_format()`, `vpu_helper_find_sibling()`, `vpu_helper_match_format()`, and `vpu_helper_enum_format()`.
- Dimension helpers: `vpu_helper_valid_frame_width()` and `vpu_helper_valid_frame_height()` clamp/align to core resources.
- Plane-size helpers support NV12, NV12M, tiled 8L128, 10-bit tiled, and default single-plane formats.
- Stream-buffer helpers copy from/to firmware circular buffers, memset circular ranges, and compute free/used space from firmware buffer descriptors.
- `vpu_helper_g_volatile_ctrl()` supplies min-buffer-count V4L2 volatile control values.
- `vpu_helper_find_startcode()` finds H.264 start codes in a circular stream buffer.
- `vpu_id_name()` and `vpu_codec_state_name()` produce readable debug names.
- H.264/HEVC profile and level mapping helpers translate parsed firmware IDs to V4L2 control enums.

## Control Flow

- Format enumeration walks `inst->formats`, filters unsupported firmware formats through `vpu_iface_check_format()`, and returns matching type/index entries.
- Try/set-format paths call dimension and plane-size helpers to normalize user-requested sizes and buffer layout.
- Encoder output-copy and decoder input-copy paths use circular buffer helpers to handle wraparound at `phys + length`.
- Stream-buffer free/used space is computed from the firmware-visible descriptor fetched through `vpu_iface_get_stream_buffer_desc()`.
- Start-code detection reads bytes through `vpu_helper_read_byte()` and tracks a rolling H.264 `0x00000001` pattern.
- Profile/level helpers use local mapping tables and H.264 constraint flag special cases for constrained baseline and level 1b.

## Dependencies

- Depends on `vpu_rpc.h` for firmware format checks and stream-buffer descriptors.
- Depends on `vpu_core.c` through `vpu_get_resource()` for dimension limits.
- Uses `vpu_defs.h` for command/message IDs and codec-info structures.
- Uses V4L2 pixel formats, controls, and buffer plane constants.

## Integration Points

- `vdec.c` and `venc.c` rely on these helpers for format negotiation, buffer sizing, stream-buffer flow control, and volatile controls.
- `vpu_dbg.c` uses stream-buffer occupancy and readable names for diagnostics.
- `vpu_malone.c` uses circular copy/memset helpers and codec profile/level mapping through decoder sequence-header handling.
- `vpu_color.c` uses `vpu_helper_find_in_array_u8()` for color table reverse lookup.

## Risks

- Circular buffer helpers accept physical-pointer-style offsets; wrong base/end validation can corrupt stream data or reject valid wraparound pointers.
- `vpu_helper_find_in_array_u8()` returns zero when not found, which can be ambiguous with a valid table index.
- Plane-size formulas encode hardware alignment assumptions; wrong stride/interlace handling produces undersized buffers.
- Format enumeration silently filters formats disabled by fuses or firmware adapter checks, so userspace-visible capabilities depend on runtime platform state.
- H.264 start-code stripping only supports H.264; using it on other formats intentionally returns zero.

## Test/Build Signals

- Build signal: helper prototypes from `vpu_helpers.h` resolve for all front ends and support files.
- Format signal: `VIDIOC_ENUM_FMT` and `TRY_FMT` should reflect fuse/firmware-supported formats and aligned dimensions.
- Buffer signal: stream-buffer free/used debugfs values should match firmware descriptor changes during encode/decode.
- Codec signal: H.264/HEVC profile and level controls update correctly after decoder sequence headers.
