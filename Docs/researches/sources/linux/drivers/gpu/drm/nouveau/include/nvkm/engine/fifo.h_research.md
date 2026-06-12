# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/fifo.h

## Purpose
This NVKM engine header declares the public interface for channel groups, channels, runlists, fault reporting, and FIFO scheduling. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_fault_data`, `nvkm_chan`, `nvkm_chan_func`, `nvkm_cgrp`, `nvkm_gpuobj`, `nvkm_vmm`, `nvkm_memory`, `nvkm_ramht`, `nvkm_gsp_object`, `nvkm_vctx`, `list_head`, `nvkm_engine`, `nvkm_object`, `nvkm_fifo`, `nvkm_fifo_func`, `nvkm_chid`, `nvkm_event`, `nvkm_inth`, `nvkm_vma`, `mutex`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_chan_put`, `nvkm_fifo_fault`, `nvkm_fifo_pause`, `nvkm_fifo_start`, `nvkm_fifo_ctxsw_in_progress`, `nv04_fifo_new`, `nv10_fifo_new`, `nv17_fifo_new`, `nv40_fifo_new`, `nv50_fifo_new`, `g84_fifo_new`, `g98_fifo_new`, `gf100_fifo_new`, `gk104_fifo_new`, `gk110_fifo_new`, `gk208_fifo_new`, `gk20a_fifo_new`, `gm107_fifo_new`, `gm200_fifo_new`, `gp100_fifo_new`, `gv100_fifo_new`, `tu102_fifo_new`, `ga100_fifo_new`, `ga102_fifo_new`.
- Macros/constants: `__NVKM_FIFO_H__`, `NVKM_FIFO_ENGN_NR`, `NVKM_FIFO_NONSTALL_EVENT`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 19 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for channel groups, channels, runlists, fault reporting, and FIFO scheduling. It also exposes inline/helper operations for runtime dispatch. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`, `<core/object.h>`, `<core/event.h>`, `<subdev/gsp.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nv04_fifo_new`, `nv10_fifo_new`, `nv17_fifo_new`, `nv40_fifo_new`, `nv50_fifo_new`, `g84_fifo_new`, `g98_fifo_new`, `gf100_fifo_new`, `gk104_fifo_new`, `gk110_fifo_new` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach channel groups, channels, runlists, fault reporting, and FIFO scheduling to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_fifo_new`, `nv10_fifo_new`, `nv17_fifo_new`, `nv40_fifo_new`, `nv50_fifo_new`, `g84_fifo_new`, `g98_fifo_new`, `gf100_fifo_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
