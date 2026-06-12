# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/base827c.c

## Purpose
This file adapts the base-channel image programming for 827c-class display hardware while reusing the 507c common base-window infrastructure.

## Important APIs/Data Structures
- `base827c_image_set()` emits NV827C methods for present control, ISO contexts, processing/conversion, surface offsets, size, storage, and parameters.
- `base827c` is the function table combining shared 507c helpers with the 827c image emitter.
- `base827c_new()` constructs the channel through `base507c_new_()` with 827c behavior.

## Control Flow
During commit, the generic window path calls `base827c_image_set()` instead of the 507c version. The function emits two ISO context handles, writes high/low surface offset slots, applies FP16 conversion when needed, and programs surface storage/format fields. Construction mirrors 507c but passes the 827c function table.

## Dependencies
It depends on `base.h`, NVIF push helpers, and NV827C hardware method definitions. It reuses common format support and helper functions declared in `base.h` and implemented in `base507c.c`.

## Integration Points
`nv50_base_new()` selects this implementation for G82/GT200/GT214 class base channels. It plugs into the same `nv50_wndw` primary plane and atomic commit machinery as other base classes.

## Risks
The 827c surface storage method ordering differs from 507c, so reusing atom fields requires correct generation-specific packing. The function table still advertises core-owned output LUT behavior from 507c, which must match 827c hardware.

## Test/Build Signals
Signals include successful construction on 827c-supported hardware, scanout with pitch and block-linear layouts, correct FP16 gain/offset behavior, and passing base update/notifier/semaphore paths inherited from 507c.
