# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_plane.c

## Purpose
Implements MediaTek DRM plane state management, atomic checks, async cursor updates, framebuffer address calculation, plane property setup, and pending state handoff to CRTC/component code.

## Important APIs/Data Structures
Uses `struct mtk_plane_state` and its embedded `mtk_plane_pending_state`. `mtk_plane_update_new_state()` computes pending enable, pitch, format, modifier, DMA address, AFBC header/data addresses, destination rectangle, rotation, and color encoding. `mtk_plane_init()` creates the universal plane and immutable zpos, rotation, alpha, and blend properties.

## Control Flow
Plane reset allocates/clears MediaTek state and sets default RGB565 linear pending format. Duplicate/destroy copy or free the extended state. Atomic check delegates hardware-specific validation to `mtk_crtc_plane_check()` then uses DRM helper checks with no scaling. Atomic update computes pending state and marks dirty; disable marks pending disabled and calls `mtk_crtc_plane_disable()`; async cursor update updates selected state fields, swaps framebuffer references, marks async dirty, and calls `mtk_crtc_async_update()`.

## Dependencies
Depends on DRM atomic, GEM DMA framebuffer objects, DRM blend/fourcc helpers, MediaTek CRTC/DDP/driver headers, and AFBC constants in `mtk_plane.h`.

## Integration Points
The pending state is consumed by MediaTek CRTC and display component layer configuration, including ETHDR. Plane initialization is called by MediaTek DRM setup code with format lists and blend mode masks supplied by components.

## Risks
The modifier support callback only accepts linear, while `mtk_plane_update_new_state()` contains AFBC address calculation used when a non-linear modifier reaches it. Async updates are cursor-only and require an existing framebuffer. DMA address offset math assumes object zero and format block assumptions.

## Test/Build Signals
Build requires DRM atomic/GEM DMA APIs. Runtime validation includes successful plane creation, property creation, atomic commits without scaling, correct cursor async updates, and correct pending dirty/async_dirty consumption by CRTC code.
