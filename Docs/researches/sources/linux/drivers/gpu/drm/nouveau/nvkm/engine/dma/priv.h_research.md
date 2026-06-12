# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/priv.h

## Purpose
Declares the private DMA engine interfaces shared by the common DMA engine and generation-specific DMA object implementations.

## Important APIs and Data Structures
Important declarations are `struct nvkm_dmaobj_func` with a `bind` callback, `struct nvkm_dma_func` with a `class_new` callback, the `nvkm_dma(p)` container macro, and `nvkm_dma_new_`. These are the private contracts between `base.c`, generation constructor files, and `user*.c` encoders.

## Control Flow
There is no runtime control flow. The header shapes control flow by requiring object creation to pass through `class_new` and later GPU-object binding to pass through `nvkm_dmaobj_func.bind`.

## Dependencies
It includes public `<engine/dma.h>` and relies on NVKM object, GPU object, device, and subdevice type declarations provided transitively.

## Integration Points
This header is included by all DMA C files in the subset. It connects the engine-level constructor path to the per-DMA-object binding path used when channels materialize DMA descriptors in GPU memory.

## Risks
Interface drift is the main risk. Changing callback signatures would affect all generation implementations. The private header does not enforce semantic constraints such as accepted targets, access modes, or descriptor sizes; those remain per-generation responsibilities.

## Test and Build Signals
Build signals are broad: all DMA source files must compile against this header. Runtime signals are indirect through successful DMA object creation and binding.
