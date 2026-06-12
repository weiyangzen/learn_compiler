# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/sw.h

## Purpose
This NVKM engine header declares the public interface for software engine method dispatch. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_sw`, `nvkm_sw_func`, `nvkm_engine`, `list_head`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_sw_mthd`, `nv04_sw_new`, `nv10_sw_new`, `nv50_sw_new`, `gf100_sw_new`.
- Macros/constants: `__NVKM_SW_H__`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 4 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for software engine method dispatch. It also exposes inline/helper operations for runtime dispatch. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nv04_sw_new`, `nv10_sw_new`, `nv50_sw_new`, `gf100_sw_new` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach software engine method dispatch to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_sw_new`, `nv10_sw_new`, `nv50_sw_new`, `gf100_sw_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
