# Research: sources/linux/drivers/media/platform/amphion/vpu_helpers.h

## Purpose

This header declares shared helper functions and small inline utilities used across the Amphion driver for format lookup, dimension validation, stream-buffer manipulation, color conversion, ID mapping, and codec profile/level translation.

## Important APIs/Data Structures

- `struct vpu_pair` is a generic source/destination ID mapping entry used by firmware-specific conversion tables.
- Format and geometry helper declarations cover V4L2 type checks, format enumeration, sibling matching, and valid frame width/height.
- Stream-buffer helper declarations cover plane sizing, circular copy, circular memset, free/used space, byte reading, pointer stepping, start-code search, and KMP search prototypes.
- Color conversion declarations expose `vpu_color_cvrt_*` helpers implemented in `vpu_color.c`.
- Mapping helpers `vpu_find_dst_by_src()` and `vpu_find_src_by_dst()` support command/message ID conversion.
- Codec helpers expose H.264 and HEVC profile/level mapping from `struct vpu_dec_codec_info`.

## Control Flow

- Front ends include this header to normalize formats and buffer sizes before accepting V4L2 ioctls.
- Firmware adapters include it for stream-buffer writes, scode insertion, and command/message conversion tables.
- Debugfs code includes it for readable state names and stream-buffer occupancy.
- Inline `vpu_helper_step_walk()` and `vpu_helper_read_byte()` provide low-overhead circular-buffer pointer operations used by copy and start-code logic.

## Dependencies

- Includes `vpu_defs.h` for shared payload and ID definitions.
- Requires users to include shared VPU/V4L2 types such as `struct vpu_inst`, `struct vpu_format`, `struct vpu_buffer`, and V4L2 pixel/control constants.
- Implemented by `vpu_helpers.c` and `vpu_color.c`.

## Integration Points

- `vdec.c` and `venc.c` use most format, stream-buffer, volatile-control, and codec mapping helpers.
- `vpu_malone.c` uses `struct vpu_pair` and circular stream-buffer helpers for firmware command/message translation and bitstream injection.
- `vpu_dbg.c` uses state-name and stream-buffer helpers to generate diagnostic output.

## Risks

- Inline circular pointer helpers assume `pos` is in the same physical address domain as `stream_buffer->phys`; callers passing byte offsets instead of physical pointers will get wrong wrap behavior.
- KMP helper prototypes are declared here but not visible in the listed implementation snippet; callers must verify definitions exist in the complete build.
- Helper functions generally return `-EINVAL` or zero on unsupported cases, so callers must distinguish unsupported, empty, and error states carefully.

## Test/Build Signals

- Build signal: all helper declarations match their implementations and no caller needs private prototypes.
- Runtime signal: format ioctls, stream-buffer accounting, colorspace conversion, and profile/level updates exercise the declared helpers.
- Static signal: `rg` users should see no direct duplicate implementation of these helpers in codec front ends.
