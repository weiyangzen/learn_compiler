# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/gr.h

## Purpose
This NVKM engine header declares the public interface for graphics engine units, context switch control, and zcull metadata. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_gr_zcull_info`, `nvkm_gr`, `nvkm_gr_func`, `nvkm_engine`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_gr_units`, `nvkm_gr_tlb_flush`, `nvkm_gr_ctxsw_pause`, `nvkm_gr_ctxsw_resume`, `nvkm_gr_ctxsw_inst`, `nv04_gr_new`, `nv10_gr_new`, `nv15_gr_new`, `nv17_gr_new`, `nv20_gr_new`, `nv25_gr_new`, `nv2a_gr_new`, `nv30_gr_new`, `nv34_gr_new`, `nv35_gr_new`, `nv40_gr_new`, `nv44_gr_new`, `nv50_gr_new`, `g84_gr_new`, `gt200_gr_new`, `mcp79_gr_new`, `gt215_gr_new`, `mcp89_gr_new`, `gf100_gr_new`.
- Macros/constants: `__NVKM_GR_H__`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 41 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for graphics engine units, context switch control, and zcull metadata. It also exposes inline/helper operations for runtime dispatch. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nv04_gr_new`, `nv10_gr_new`, `nv15_gr_new`, `nv17_gr_new`, `nv20_gr_new`, `nv25_gr_new`, `nv2a_gr_new`, `nv30_gr_new`, `nv34_gr_new`, `nv35_gr_new` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach graphics engine units, context switch control, and zcull metadata to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_gr_new`, `nv10_gr_new`, `nv15_gr_new`, `nv17_gr_new`, `nv20_gr_new`, `nv25_gr_new`, `nv2a_gr_new`, `nv30_gr_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
