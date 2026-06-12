# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/dma.h

## Purpose
This NVKM engine header declares the public interface for DMA object engine and DMA object constructors. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_client`, `nvkm_dmaobj`, `nvkm_dmaobj_func`, `nvkm_dma`, `nvkm_object`, `nvkm_dma_func`, `nvkm_engine`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nv04_dma_new`, `nv50_dma_new`, `gf100_dma_new`, `gf119_dma_new`, `gv100_dma_new`.
- Macros/constants: `__NVKM_DMA_H__`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 5 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for DMA object engine and DMA object constructors. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`, `<core/object.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nv04_dma_new`, `nv50_dma_new`, `gf100_dma_new`, `gf119_dma_new`, `gv100_dma_new` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach DMA object engine and DMA object constructors to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_dma_new`, `nv50_dma_new`, `gf100_dma_new`, `gf119_dma_new`, `gv100_dma_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
