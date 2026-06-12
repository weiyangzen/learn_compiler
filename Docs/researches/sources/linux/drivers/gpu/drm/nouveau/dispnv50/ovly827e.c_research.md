# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/ovly827e.c

## Purpose
`ovly827e.c` updates the baseline overlay implementation for NV827E/GT200/GT214 classes. It adds newer image method fields, notification reset/wait helpers, and an expanded format list.

## Important APIs/data structures
It exports `ovly827e_ntfy_wait_begun()`, `ovly827e_ntfy_reset()`, `ovly827e_format[]`, and `ovly827e_new()`. The private `ovly827e` function table reuses baseline acquire/release/scale/update helpers and supplies NV827E image programming plus notifier helpers.

## Control flow
Image programming emits present control, context DMA, opaque-suspend-base composition, offset, size, storage, and params. Notifier reset clears timestamp fields and marks status as not begun; wait polls until status becomes begun or times out.

## Dependencies
It depends on `ovly.h`, `atom.h`, `nouveau_bo.h`, NVIF push/timer helpers, and `cl827e` definitions.

## Integration points
Selected by `nv50_ovly_new()` for G82, GT200, and GT214 overlay channel classes. Its notifier helpers are reused by `ovly907e`.

## Risks
Notifier polling has a 2-second timeout and very short sleep intervals. Image method semantics differ slightly from NV507E, so reused helper assumptions must remain compatible. Format support adds XBGR2101010, which must match head and window format translation.

## Test/build signals
Build validates notifier macros and NV827E fields. Runtime signals include overlay present notifications reaching BEGUN, 10-bit overlay format scanout, and no timeout logs from plane commit.
