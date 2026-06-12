# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_crtc.h

## Purpose
Defines Nouveau's CRTC wrapper and the small public CRTC helper surface used by display, connector, cursor, and vblank paths.

## Important APIs/Data Structures
`struct nouveau_crtc` embeds `drm_crtc` and stores nvif head/event objects, index, saved DPMS/FP state, image and cursor state, LUT depth, and generation-specific save/restore callbacks. Cursor state includes BO, offset, and function pointers for position, visibility, and offset updates.

## Control Flow
Callers convert between DRM and Nouveau CRTC pointers with `nouveau_crtc` and `to_drm_crtc`. Legacy cursor setup is declared as `nv04_cursor_init`.

## Dependencies
Includes DRM CRTC, nvif head, and nvif event headers. It references `struct nouveau_bo` through cursor state without including the BO header directly.

## Integration Points
Used by display vblank/scanout position, connector lookup for active CRTC connectors, DP code, and generation-specific display implementations.

## Risks
The structure holds both legacy display state and nvif head/event objects; suspend/resume and generation-specific display code must keep saved state coherent. Cursor callbacks can be NULL if not initialized by the backend.

## Test/Build Signals
Build signal is successful inclusion by display backends. Runtime coverage includes vblank enable/disable, cursor movement/show/hide, CRTC save/restore, and scanout position queries.
