# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/falcon.h

## Purpose
This NVKM engine header declares the public interface for Falcon microcontroller engine support. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_falcon`, `nvkm_chan`, `nvkm_falcon_func`, `nvkm_subdev`, `mutex`, `nvkm_memory`, `nvkm_engine`, `nvkm_device`, `nvkm_falcon_func_pio`, `nvkm_falcon_func_dma`, `nvkm_sclass`.
- Enums: `nvkm_falcon_dmaidx`, `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_falcon_get`, `nvkm_falcon_put`, `nvkm_falcon_new_`, `nvkm_falcon_rd32`, `nvkm_falcon_wr32`, `nvkm_falcon_mask`, `nvkm_falcon_load_imem`, `nvkm_falcon_load_dmem`, `nvkm_falcon_start`.
- Macros/constants: `__NVKM_FLCNEN_H__`, `nvkm_falcon`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 1 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for Falcon microcontroller engine support. It also exposes inline/helper operations for runtime dispatch. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nvkm_falcon_new_` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach Falcon microcontroller engine support to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_falcon_new_` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
