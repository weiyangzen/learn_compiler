# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c

## Purpose
This file implements AMD DM DRM plane support. It maps DRM formats, modifiers, blending, scaling, framebuffer pinning, cursor updates, color properties, and plane initialization onto DC plane state and AMD buffer objects.

## Important APIs/Data Structures
Exported APIs include `amdgpu_dm_plane_get_format_info`, `amdgpu_dm_plane_fill_blending_from_plane_state`, `amdgpu_dm_plane_fill_plane_buffer_attributes`, `amdgpu_dm_plane_helper_check_state`, `amdgpu_dm_plane_fill_dc_scaling_info`, `amdgpu_dm_plane_get_cursor_position`, `amdgpu_dm_plane_handle_cursor_update`, `amdgpu_dm_plane_init`, and `amdgpu_dm_plane_is_video_format`. Important structures include DRM `drm_plane_state`, `drm_framebuffer`, `drm_format_info`, AMD `amdgpu_framebuffer`, `amdgpu_bo`, and DC `dc_plane_state`, `dc_tiling_info`, `plane_size`, `dc_plane_dcc_param`, `dc_plane_address`, and `dc_scaling_info`.

## Control Flow
Plane initialization selects formats by plane type and DC capabilities, builds modifier lists by GPU family, initializes DRM universal planes, attaches zpos/blend/color/rotation/damage properties, registers helpers, and resets state. Atomic check validates DRM viewport/scaling, rejects incompatible color pipeline plus CRTC degamma usage, translates DRM scaling to DC rectangles, and calls `dc_validate_plane`. Framebuffer prepare pins the BO into a display domain, allocates GART, stores GPU address, retains a BO reference, and fills DC buffer attributes for newly created DC plane states. Cleanup unpins and unreferences the BO.

Cursor async updates swap framebuffer state, copy geometry, compute clipped cursor position/hotspot, program cursor attributes and position through DC while holding `dc_lock`, and emit ISM events. Modifier helpers populate GFX9/GFX10/GFX11/GFX12 AMD format modifiers and validate DCC constraints against DC compression caps.

## Dependencies
The file depends on DRM atomic helpers, plane helpers, GEM framebuffer helpers, format modifiers, AMD TTM/BO APIs, ASIC family/IP version helpers, DC caps and validation functions, tracepoints, and color-management support. GFX11 modifier discovery reads `GB_ADDR_CONFIG` registers.

## Integration Points
It plugs into DRM through `drm_plane_funcs` and `drm_plane_helper_funcs`. It feeds DC with plane buffer attributes, scaling rectangles, cursor programming, and DCC/tiling metadata. It integrates with amdgpu display scanout panic paths and optional private or upstream color pipeline property models.

## Risks
Modifier generation is ASIC-specific and easy to regress for new GPU families. DCC validation must match both DRM modifier semantics and DC hardware caps; accepting unsupported DCC can fail scanout, while rejecting valid DCC hurts performance. BO pin/unpin and reference symmetry is critical. Cursor updates assume valid CRTC state when an FB is present, and async overlay/cursor restrictions must stay aligned with DRM expectations. The NV12 nonzero-source rejection for early DCN is a hardware workaround that can reject otherwise legal DRM planes.

## Test/Build Signals
Build coverage should include `AMD_PRIVATE_COLOR` and non-private color paths, multiple ASIC family definitions, and DRM modifier support. Runtime signals include atomic plane checks, framebuffer pin/unpin failures, cursor movement and disable paths, DCC scanout on GFX9-GFX12, video format scaling limits, panic flush behavior, and `trace_amdgpu_dm_plane_atomic_check`/`trace_amdgpu_dm_atomic_update_cursor`.
