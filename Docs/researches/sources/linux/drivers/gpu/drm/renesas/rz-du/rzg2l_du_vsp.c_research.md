# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.c

## Purpose
This file implements the RZ/G2L DU compositor integration with VSP1. It creates VSP-backed DRM planes, sends plane updates to VSP1, configures the LIF feeding the DU CRTC, and forwards VSP completion to DRM vblank/page-flip/CRC handling.

## Important APIs and Data Structures
Public functions are `rzg2l_du_vsp_init()`, `rzg2l_du_vsp_enable()`, `rzg2l_du_vsp_disable()`, `rzg2l_du_vsp_atomic_flush()`, and `rzg2l_du_vsp_get_drm_plane()`. Private data uses `struct rzg2l_du_vsp_plane`, `struct rzg2l_du_vsp_plane_state`, `rzg2l_du_vsp_formats`, and VSP1 `vsp1_du_*` configs.

## Control Flow
Initialization finds the VSP device, registers managed cleanup, initializes VSP1 DU support, and creates two DRM planes: primary for the CRTC count and overlay for the remaining plane. Plane atomic check validates no scaling and caches format metadata. Atomic update writes VSP input config for visible planes or disables the RPF. CRTC enable installs the LIF config with callback. Atomic flush commits the VSP pipe. Completion handles vblank, page flips, and CRC.

## Dependencies
It depends on DRM atomic/plane helpers, DMA GEM framebuffer helpers for physical addresses, VSP1 media API, OF platform lookup, and local KMS/CRTC/driver structures.

## Integration Points
KMS VSP initialization creates these planes before CRTC creation. The CRTC obtains its primary plane with `rzg2l_du_vsp_get_drm_plane()`. CRTC enable/disable/flush call directly into this file.

## Risks
Unlike R-Car DU VSP, this path uses DMA addresses directly from GEM DMA objects and does not map imported sg tables in this file. Plane lookup by `pipe_index` depends on plane index assignment. Alpha stripping handles only selected ARGB formats.

## Test and Build Signals
Runtime signals include VSP1 initialization, two plane creation, successful no-scaling atomic checks, visible overlay updates, vblank/page-flip callbacks, and CRC entries.
