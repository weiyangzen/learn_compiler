# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/xtensa.h

## Purpose
This NVKM engine header declares the public interface for Xtensa-based engine wrapper. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_xtensa`, `nvkm_xtensa_func`, `nvkm_engine`, `nvkm_memory`, `nvkm_device`, `nvkm_sclass`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_xtensa_new_`.
- Macros/constants: `__NVKM_XTENSA_H__`, `nvkm_xtensa`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 1 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for Xtensa-based engine wrapper. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nvkm_xtensa_new_` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach Xtensa-based engine wrapper to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_xtensa_new_` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
