# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_crtc.c

## Purpose
This file implements MediaTek DRM CRTC objects over a chain of DDP components. It owns CRTC state, plane assignment to DDP layers, hardware path enable/disable, atomic update flushing, vblank/page-flip handling, optional CMDQ command submission, route-dependent output selection, and CRTC creation.

## Important APIs and Data Structures
`struct mtk_crtc` wraps `struct drm_crtc` and tracks enabled state, pending vblank event, plane array/layer count, pending plane flags, optional CMDQ client/packet/event, MMSYS device, DMA device, mutex, component chain, connector routes, and hardware/config locks. `struct mtk_crtc_state` extends DRM CRTC state with pending mode dimensions and refresh. Exported APIs include `mtk_crtc_create()`, `mtk_crtc_plane_check()`, `mtk_crtc_plane_disable()`, `mtk_crtc_async_update()`, and `mtk_crtc_dma_dev_get()`.

## Control Flow
CRTC creation validates all path components, allocates state, gets an `mtk_mutex`, registers vblank callbacks on DDP components, creates planes based on layer-capable components, initializes the DRM CRTC, enables color management, and optionally sets up CMDQ. Atomic enable powers the first component, updates routed output, initializes DDP hardware, and enables vblank. Hardware init powers the DRM device domain, prepares mutex/clocks, connects the DDP path through component or MMSYS hooks, adds components to the mutex, configures/starts components, and configures all layers disabled. Atomic flush applies color management and calls `mtk_crtc_update_config()`, which marks dirty pending plane state and writes registers directly, through shadow-register mutex acquire/release, or through CMDQ.

## Dependencies
This file depends on DRM atomic/vblank helpers, MediaTek MMSYS and mutex APIs, optional CMDQ mailbox APIs, runtime PM, plane state from `mtk_plane.h`, component wrappers from `mtk_ddp_comp.h`, and private SoC routing data from `mtk_drm_drv.h`.

## Integration Points
The main DRM driver calls `mtk_crtc_create()` for each available path. DDP component drivers provide callbacks for clocks, config, layers, vblank, color management, and route operations. Plane helpers call the exported plane check/disable/async update functions.

## Risks
Synchronization is subtle: `hw_lock`, `config_lock`, CMDQ callbacks, vblank IRQs, and DRM event locks all interact. CMDQ timeout handling is based on a three-vblank counter. Hardware fini removes components both before and inside the disconnect loop, so changes need careful review against mutex/component semantics. Route selection depends on connector encoder masks and precomputed encoder indexes.

## Test and Build Signals
Build signals require `CONFIG_DRM_MEDIATEK` with and without reachable `CONFIG_MTK_CMDQ`. Runtime signals include CRTC creation per path, plane init count matching component layer counts, successful atomic modesets, vblank/page-flip completion, CMDQ callback completion without timeout logs, and clean enable/disable cycles.
