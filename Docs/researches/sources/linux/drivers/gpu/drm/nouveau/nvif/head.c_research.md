# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/head.c

## Purpose
Wraps NVIF display head object construction and vblank event creation.

## Important APIs/data structures
Exports `nvif_head_ctor()`, `nvif_head_dtor()`, and `nvif_head_vblank_event_ctor()`. Uses `struct nvif_head`, `struct nvif_head_v0`, and NVIF event helpers.

## Control flow
Constructor creates an `NVIF_CLASS_HEAD` object with an ID under a display object. Vblank event creation delegates to `nvif_event_ctor()` with the head ID as handle and a wait flag.

## Dependencies
Depends on NVIF display object, event wrappers, head interface `if0013`, and logging macros.

## Integration points
Used by display code to represent CRTCs/heads and attach vblank notifications.

## Risks
The file does not interpret returned head capabilities; callers rely on successful object creation only. Event wait mode must match the intended vblank delivery path.

## Test/build signals
Runtime validation includes head object creation for every bit in `head_mask` and vblank event delivery under modeset.
