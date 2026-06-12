# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/core.c

## Purpose
This file selects and destroys NV50 display core DMA channel implementations. It maps supported display core object classes to generation-specific constructors.

## Important APIs/Data Structures
- `nv50_core_new()` contains the display core class table, from NV50 through GB202/Blackwell.
- `nv50_core_del()` destroys the core DMA channel and frees `struct nv50_core`.

## Control Flow
Initialization calls `nvif_mclass()` with ordered core-channel candidates. On success it dispatches to the selected constructor; on failure it logs `No supported core channel class`. Destruction tears down the DMA channel with `nv50_dmac_destroy()` and nulls the caller's pointer.

## Dependencies
It depends on `core.h`, `nvif/class.h`, `nv50_disp(drm->dev)`, and the constructors declared for each generation.

## Integration Points
The selected core object provides method emitters for global display update, heads, outputs, CRC, and window ownership. Other display objects rely on `disp->core` being constructed before they choose capabilities or emit methods.

## Risks
Class table order and constructor mapping define hardware support. Incorrect mapping can select a function table with incompatible method encodings. Destruction assumes no other user still references the core channel.

## Test/Build Signals
Build signals include all constructor symbols resolving. Runtime signals include successful core allocation on supported GPUs and no class selection error during display initialization.
