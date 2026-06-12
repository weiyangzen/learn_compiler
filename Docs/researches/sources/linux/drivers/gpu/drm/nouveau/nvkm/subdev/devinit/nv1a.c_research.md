# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/nv1a.c

## Purpose
This file provides a minimal NV1A devinit binding that reuses NV04 destructor, preinit, post, and PLL programming without a custom memory-init hook.

## Important APIs/Data Structures
The exported constructor is `nv1a_devinit_new`. The static `nvkm_devinit_func` references NV04 shared callbacks.

## Control Flow
There is no custom runtime logic. Construction delegates to `nv04_devinit_new_`, and subsequent lifecycle calls execute shared NV04 behavior.

## Dependencies
Depends on `nv04.h`, BIOS init declarations, and the shared NVKM devinit framework.

## Integration Points
Used as a chipset-specific devinit constructor where NV04 common behavior is sufficient.

## Risks
Absence of a memory-init hook assumes firmware or common init handles memory adequately. If NV1A variants need probing, this binding would not perform it.

## Test/Build Signals
Build requires NV04 helper linkage. Runtime signs are successful BIOS post and PLL setting without custom memory probing.
