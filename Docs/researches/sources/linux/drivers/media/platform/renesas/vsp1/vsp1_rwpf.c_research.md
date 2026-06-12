# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_rwpf.c

## Purpose
`vsp1_rwpf.c` provides V4L2 subdevice pad operations and common controls for both Read Pixel Formatter and Write Pixel Formatter entities. It handles media bus code enumeration, frame-size enumeration, format propagation, RPF crop selection, and alpha-component control setup.

## Important APIs/Data Structures
The exported objects are `vsp1_rwpf_subdev_ops` and `vsp1_rwpf_init_ctrls()`. The static `rwpf_codes` array exposes AYUV, ARGB, and AHSV media bus formats. Format handling uses `RWPF_PAD_SINK`, `RWPF_PAD_SOURCE`, entity states, `struct v4l2_mbus_framefmt`, and RPF-only crop rectangles. `V4L2_CID_ALPHA_COMPONENT` updates `rwpf->alpha`.

## Control Flow
Enumeration allows normal VSP1 entity codes on the sink pad. On the source pad it mirrors the sink size and permits RGB/YUV conversion, while HSV can only pass through as HSV. `set_fmt` clamps sink dimensions, adjusts color-space fields, updates RPF crop, propagates sink format to source, and swaps source width/height when WPF rotation is active. Source-pad `set_fmt` changes only format code and YCbCr encoding/quantization when a valid RGB/YUV CSC request is made. Selection operations are RPF sink-only and clamp crops inside the frame, with even alignment for AYUV.

## Dependencies
This file depends on V4L2 subdev state helpers, VSP1 entity state helpers, `vsp1_entity_adjust_color_space()`, RWPF data definitions, and video queue state for rotation side effects in WPF-owned data.

## Integration Points
`vsp1_rpf_create()` and `vsp1_wpf_create()` install these subdev ops. `vsp1_video_verify_format()` depends on these active formats matching the video node. RPF partitioning consumes sink crop state set here.

## Risks
HSV conversion restrictions and CSC flags are subtle; loosening them can expose unsupported hardware paths. Crop alignment for YUV intentionally relies on later video-device validation for odd sink formats. Rotation changes source dimensions and can conflict with allocated buffers if not coordinated by WPF controls.

## Test/Build Signals
Build should cover V4L2 subdev ops. Runtime tests should enumerate/set formats on both pads, verify RGB/YUV CSC flags, reject HSV conversion, crop AYUV on even boundaries, and stream after rotation/crop changes.
