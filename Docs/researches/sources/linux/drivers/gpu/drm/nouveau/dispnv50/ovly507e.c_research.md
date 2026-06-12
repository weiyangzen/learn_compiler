# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/ovly507e.c

## Purpose
`ovly507e.c` implements the baseline legacy overlay window for NV507E. It programs overlay image state, source/destination scaling, basic acquire/release logic, and shared construction for later overlay generations.

## Important APIs/data structures
Exported APIs are `ovly507e_scale_set()`, `ovly507e_release()`, `ovly507e_acquire()`, `ovly507e_new_()`, and `ovly507e_new()`. The private `ovly507e` function table supplies acquire/release, notifier, image, scale, and update callbacks. The format list includes YUYV, UYVY, XRGB8888, and XRGB1555.

## Control flow
Acquire validates plane state with no scaling and records overlay bytes-per-pixel in the head atom. Image set emits present control, context DMA, composition, offset, size, storage, and params methods. The shared constructor creates the DRM overlay plane, allocates the overlay DMAC channel, and initializes notifier/semaphore offsets and interlock data.

## Dependencies
It depends on `ovly.h`, `atom.h`, DRM atomic helper/fourcc APIs, NVIF display channel arguments, NVIF push helpers, `cl507e` register definitions, and shared base-channel notifier/update helpers.

## Integration points
`nv50_ovly_new()` selects this implementation for NV50 overlay classes. Later overlay files call `ovly507e_new_()` with newer function tables and format arrays.

## Risks
The acquire path disallows scaling despite a scale setter, because min and max scaling are both `DRM_PLANE_NO_SCALING`. Interlock bit layout differs by generation and is supplied by callers; wrong data can flush the wrong channel.

## Test/build signals
Build validates NV507E methods and shared helper prototypes. Runtime signals include legacy overlay plane creation, correct format exposure, overlay enable/disable through head bounds, and notifier completion after image updates.
