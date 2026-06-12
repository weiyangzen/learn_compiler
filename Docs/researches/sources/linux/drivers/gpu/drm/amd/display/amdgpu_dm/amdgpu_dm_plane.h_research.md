# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.h

## Purpose
This header exposes the AMD DM plane helper API used by atomic commit/check code, cursor paths, and framebuffer-to-DC translation.

## Important APIs/Data Structures
The header declares helpers for cursor position/update, DC scaling conversion, plane state validation, framebuffer buffer-attribute filling, plane initialization, format lookup, blending derivation, and video-format identification. It depends on DC structures such as `dc_cursor_position`, `dc_scaling_info`, `dc_tiling_info`, `plane_size`, `dc_plane_dcc_param`, and `dc_plane_address`.

## Control Flow
Callers use the validation helpers during DRM atomic check, use buffer-attribute filling after framebuffer GPU address is known, and use cursor helpers for async cursor updates. `amdgpu_dm_plane_init` is the setup entry point that binds DRM plane functions and properties.

## Dependencies
It includes `dc.h` and references DRM plane/CRTC state, AMD device/framebuffer/display-manager types, and DC pixel/rotation enums. The header is intentionally declarative and leaves implementation details to `amdgpu_dm_plane.c`.

## Integration Points
It is consumed by AMD DM atomic, cursor, and plane setup code to avoid duplicating DRM-to-DC conversion logic. The format and blending helpers provide common interpretation of DRM fourcc/modifier and blend state.

## Risks
The API passes many mutable output structures to `amdgpu_dm_plane_fill_plane_buffer_attributes`; callers must zero or trust the implementation to initialize all fields and must provide a valid `amdgpu_framebuffer` address. Header declarations must stay in sync with DC structure evolution.

## Test/Build Signals
Successful AMD DM builds validate prototypes against implementation. Runtime confidence comes from plane initialization, atomic validation, cursor updates, and scanout using the exported helpers.
