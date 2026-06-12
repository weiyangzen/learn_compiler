# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/mpeg.h

## Purpose
This NVKM engine header declares the public interface for legacy MPEG video engine. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_device`, `nvkm_engine`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nv31_mpeg_new`, `nv40_mpeg_new`, `nv44_mpeg_new`, `nv50_mpeg_new`, `g84_mpeg_new`.
- Macros/constants: `__NVKM_MPEG_H__`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 5 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for legacy MPEG video engine. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nv31_mpeg_new`, `nv40_mpeg_new`, `nv44_mpeg_new`, `nv50_mpeg_new`, `g84_mpeg_new` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach legacy MPEG video engine to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv31_mpeg_new`, `nv40_mpeg_new`, `nv44_mpeg_new`, `nv50_mpeg_new`, `g84_mpeg_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
