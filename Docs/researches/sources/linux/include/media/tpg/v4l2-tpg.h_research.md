# Research: sources/linux/include/media/tpg/v4l2-tpg.h

## Purpose
Defines the V4L2 test pattern generator state, pattern/color enums, allocation/fill APIs, and inline setters/getters used by virtual/video test drivers.

## Important APIs/Data Structures
- Color structs and tpg_colors/tpg_csc_colors tables define RGB and CSC test colors.
- enum tpg_pattern, tpg_quality, tpg_video_aspect, tpg_pixel_aspect, tpg_move_mode, and tgp_color_enc configure generated imagery.
- struct tpg_data stores source/crop/compose geometry, color controls, format/colorimetry, plane layout, pattern options, movement state, recalculation flags, and line buffers.
- tpg_init/alloc/free/reset_source/log_status manage lifecycle.
- tpg_fillbuffer()/tpg_fill_plane_buffer() generate output; text helpers overlay text.
- Many inline tpg_s_* setters update state and mark color/line/square recalculation flags.

## Control Flow
Drivers initialize and allocate line buffers, set format/geometry/color/pattern state, update movement counters per frame, then fill one or more planes. Setters avoid unnecessary recomputation but mark dependent cached lines or colors dirty when relevant.

## Dependencies
- linux/types.h, errno.h, random.h, slab.h, vmalloc.h, videodev2.h
- V4L2 colorimetry, field, std, fourcc, and rectangle types.

## Integration Points
- Used by V4L2 test drivers such as vivid/vimc-style generators to produce deterministic video frames.
- Format helpers expose plane count, bytesperline, chroma subsampling, and plane size to buffer queue code.

## Risks
- tpg_alloc() must match maximum line width before fill operations.
- Bytesperline calculations differ for multi-buffer versus single/interleaved layouts.
- Changing format/colorimetry without marking recalculation flags would produce stale colors, so setters should be used.
- Movement update depends on field/frame cadence.

## Test/Build Signals
Build TPG users and verify generated buffers across RGB/YUV/Bayer-like formats, multi-planar layouts, crop/compose, flips, movement, noise/static detection, text overlay, and colorimetry conversions.
