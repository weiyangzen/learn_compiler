# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_kms.c

## Purpose
Implements DRM/KMS integration for the ZynqMP DisplayPort Subsystem: planes, CRTC, encoder/bridge connector setup, dumb buffer creation, framebuffer creation, vblank handling, DRM registration, and cleanup.

## Important APIs/Data Structures
`struct zynqmp_dpsub_drm` embeds `drm_device`, two planes, one CRTC, and one encoder. Important functions include plane atomic check/update/disable, CRTC atomic enable/disable/begin/flush, `zynqmp_dpsub_drm_handle_vblank()`, `zynqmp_dpsub_drm_init()`, and cleanup.

## Control Flow
DRM init allocates a managed DRM device, initializes mode config and vblank, creates planes and CRTC, attaches the DP bridge to an encoder, creates a bridge connector, registers the DRM device, and starts fbdev client setup. Atomic commits update display layers, enable or disable display and DP vblank, and send pending events on flush.

## Dependencies
The file depends on DRM atomic helpers, GEM DMA helpers, bridge connector helpers, vblank, fbdev client setup, and internal display/DP/subsystem headers.

## Integration Points
It maps DRM planes to `dpsub->layers`, calls `zynqmp_disp_*` for layer and display programming, calls `zynqmp_dp_*` for vblank, and attaches `dpsub->bridge` created by the DP module.

## Risks
The hardware supports no scaling in plane checks. Plane format changes require disable/reconfigure ordering. Cleanup must unplug DRM and shut down atomic state before encoder/poll cleanup to avoid userspace races.

## Test/Build Signals
Build requires DRM GEM DMA/KMS helpers and bridge connector support. Runtime signals include DRM device registration, fbdev setup, atomic mode setting, vblank event delivery, and successful cleanup on remove/shutdown.
