# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/fbmem.h

## Purpose
This header provides framebuffer aperture mapping and read/write helpers for legacy memory-size and bus-width probing during devinit.

## Important APIs/Data Structures
It defines NV04/NV10 framebuffer register constants and inline helpers `fbmem_init`, `fbmem_fini`, `fbmem_peek`, `fbmem_poke`, and `fbmem_readback`.

## Control Flow
Callers map BAR1 framebuffer memory, perform atomic write-combined reads/writes at probed offsets, and unmap the aperture after probing.

## Dependencies
The header depends on BAR1 resource address/size callbacks, Linux `io_mapping`, MMIO read/write barriers, and NV04 framebuffer register definitions.

## Integration Points
Used by NV04, NV05, NV10, and NV20 devinit memory initialization to probe installed framebuffer memory characteristics.

## Risks
These helpers directly touch framebuffer memory before full memory setup. Incorrect offsets or missing BAR1 resources can corrupt probing or fail init. `fbmem_poke` relies on a write memory barrier before unmapping.

## Test/Build Signals
Build legacy devinit files. Runtime confidence comes from correct VRAM amount/width detection and absence of BAR mapping errors.
