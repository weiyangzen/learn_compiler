# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_hw_types.h

## Purpose
This header defines the core hardware-facing DC data types: plane addresses, pixel formats, tiling/swizzle modes, cursor state, color spaces, timing descriptions, DSC configuration, writeback parameters, trigger events, PHY state, and histogram controls.

## Important APIs/Data Structures
- Memory and scanout are represented by `large_integer`, `dc_plane_address`, `dc_plane_dcc_param`, `dc_flip_addrs`, and tiling/swizzle enums.
- Geometry and scaling use `dc_size`, `rect`, `plane_size`, `scaling_taps`, `dc_rotation_angle`, and scan-direction enums.
- Color/timing use `dc_color_space`, `dc_color_depth`, `dc_pixel_encoding`, `dc_crtc_timing_flags`, `dc_dsc_config`, and `dc_crtc_timing`.
- Cursor and writeback use `dc_cursor_position`, `dc_cursor_attributes`, `dpp_cursor_attributes`, `dc_dwb_params`-related enums, and MCIF buffer structs.

## Control Flow
The header has no executable flow. DC constructs these structures during atomic validation and commit, then hardware-resource code consumes them to program HUBP/DPP/DSC/OTG/writeback and related blocks.

## Dependencies
It is a foundational DC header used by `dc_types.h`, plane, stream, link, resource, and hardware block code. It relies on standard fixed-width integer and boolean types provided by kernel/DC includes.

## Integration Points
This file is the common language between DRM/KMS-facing mode or framebuffer state and AMD display hardware programming. Timing, format, tiling, cursor, DSC, and color data defined here appear throughout stream and plane state.

## Risks
Enum values and struct fields are treated as cross-module contracts. Changing them can break hardware programming, ABI-like internal assumptions, or format/timing translation. Address and DCC fields are especially sensitive because incorrect values can produce memory faults or corrupted scanout.

## Test/Build Signals
Build signals are broad because nearly all DC modules include this header. Runtime signals include successful page flips, format/modifier validation, cursor updates, DSC modes, color-space programming, writeback capture, and timing-generator operation across ASIC families.
