# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_crtc.h

## Purpose
This header exposes the MediaTek CRTC interface to the rest of the DRM driver. It defines shared color-depth constants and prototypes for CRTC creation, plane validation/update hooks, and DMA-device lookup.

## Important APIs and Data Structures
`MTK_MAX_BPC` is 10 and `MTK_MIN_BPC` is 3, used by color/dither paths. Public functions are `mtk_crtc_create()`, `mtk_crtc_plane_check()`, `mtk_crtc_plane_disable()`, `mtk_crtc_async_update()`, and `mtk_crtc_dma_dev_get()`. The header includes DRM CRTC definitions plus MediaTek DDP component, DRM private, and plane declarations.

## Control Flow
The main driver calls `mtk_crtc_create()` after component discovery. Plane code calls plane check, disable, and async update hooks during atomic validation/commit. Other buffer or DMA code can ask a CRTC for its representative DMA device through `mtk_crtc_dma_dev_get()`.

## Dependencies
The header depends on `drm_crtc.h`, `mtk_ddp_comp.h`, `mtk_drm_drv.h`, and `mtk_plane.h`. Its prototypes assume the private types and route data declared in those headers.

## Integration Points
This is the public local contract between `mtk_crtc.c`, MediaTek plane code, the main MediaTek DRM driver, and component code needing shared BPC constants.

## Risks
Because this header includes broad local driver headers, changes can increase compile coupling. The prototype for `mtk_crtc_async_update()` names its third parameter `plane_state` but the type is `struct drm_atomic_state *`; callers must follow the type rather than the parameter name.

## Test and Build Signals
Successful MediaTek DRM builds validate consumers. Runtime validation comes from plane atomic updates, CRTC creation, and DMA mapping paths that call these interfaces.
