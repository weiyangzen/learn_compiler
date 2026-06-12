# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_wb.c

## Purpose
This file implements AMD DM DRM writeback connector support for display writeback capture.

## Important APIs/Data Structures
The public API is `amdgpu_dm_wb_connector_init`. Local callbacks include encoder atomic check, connector mode generation, writeback job prepare, and cleanup. It uses `drm_writeback_connector`, `drm_writeback_job`, `amdgpu_dm_wb_connector`, `amdgpu_framebuffer`, `amdgpu_bo`, and DRM connector/encoder helper function tables.

## Control Flow
Connector initialization records the DC link, adds connector helpers, calls `drm_writeback_connector_init` with supported formats and encoder helpers, then resets connector state. Atomic check validates that a writeback framebuffer, when present, matches the CRTC mode dimensions and uses a supported format. Prepare pins the framebuffer BO into a supported display domain, allocates GART, stores the GPU address in the AMD framebuffer, and takes a BO reference. Cleanup reserves the BO, unpins it, unreserves it, and drops the reference.

## Dependencies
The file depends on DRM writeback, EDID/modeset helpers, AMD BO/TTM/display domain helpers, DC link lookup, and AMD connector state reset/duplicate helpers.

## Integration Points
It plugs into DRM writeback through connector and encoder helper callbacks. It integrates with AMD memory management to make the writeback target scanout/capture-accessible and with DC through the stored link pointer.

## Risks
Only `DRM_FORMAT_XRGB2101010` is advertised, so userspace format expectations are narrow. Framebuffer dimensions must exactly match the mode. BO pin/ref symmetry is essential; cleanup failure to reserve leaves the BO pinned. The maximum no-EDID mode is hard-coded to 3840x2160.

## Test/Build Signals
Runtime signals include writeback connector creation, mode listing up to 4K, rejection of invalid FB size/format, successful writeback BO pin/GART allocation, and cleanup after jobs. Build signals include DRM writeback API compatibility.
