# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/user.h

## Purpose
Declares the user DMA object interface and generation-specific DMA object constructors.

## Important APIs and Data Structures
Important items are the `nvkm_dmaobj(p)` container macro, `nvkm_dmaobj_ctor`, and prototypes for `nv04_dmaobj_new`, `nv50_dmaobj_new`, `gf100_dmaobj_new`, `gf119_dmaobj_new`, and `gv100_dmaobj_new`.

## Control Flow
There is no runtime flow in the header. It defines the construction sequence used by generation files: allocate a generation object, call `nvkm_dmaobj_ctor`, parse generation-specific arguments, and expose the base object.

## Dependencies
It includes `priv.h` and therefore depends on the private DMA engine contracts.

## Integration Points
This is the join point between small generation engine constructor files and the concrete `user*.c` encoders. Kbuild must include every implementation declared here.

## Risks
Prototype drift or missing implementations would break generation constructors. The header does not document per-generation argument formats, so readers must inspect the matching `user*.c` file.

## Test and Build Signals
Build signals are successful linkage of every declared constructor. Runtime signals are indirect through DMA engine class creation on each GPU generation.
