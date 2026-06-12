# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/engine/disp.h

## Purpose
This NVKM engine header declares the public interface for display engine channels, events, and GSP display objects. It lets device-generation code instantiate the engine through family-specific `*_new()` constructors and, where needed, exposes the engine-specific state and callback table used by the common NVKM engine framework.

## Important APIs/Data Structures
- Data structures: `nvkm_disp`, `nvkm_disp_func`, `nvkm_engine`, `nvkm_gsp_client`, `nvkm_gsp_device`, `nvkm_gsp_object`, `nvkm_event`, `nvkm_gsp_event`, `list_head`, `workqueue_struct`, `work_struct`, `mutex`, `nvkm_gpuobj`, `nvkm_ramht`, `nvkm_disp_chan`, `nvkm_object`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nv04_disp_new`, `nv50_disp_new`, `g84_disp_new`, `gt200_disp_new`, `g94_disp_new`, `mcp77_disp_new`, `gt215_disp_new`, `mcp89_disp_new`, `gf119_disp_new`, `gk104_disp_new`, `gk110_disp_new`, `gm107_disp_new`, `gm200_disp_new`, `gp100_disp_new`, `gp102_disp_new`, `gv100_disp_new`, `tu102_disp_new`, `ga102_disp_new`.
- Macros/constants: `__NVKM_DISP_H__`, `nvkm_disp`, `NVKM_DPYID_PLUG`, `NVKM_DPYID_UNPLUG`, `NVKM_DPYID_IRQ`, `NVKM_DISP_HEAD_EVENT_VBLANK`, `NVKM_DISP_EVENT_CHAN_AWAKEN`.

## Control Flow
This header is declarative. During device construction, Nouveau selects one of the 18 constructor prototypes based on chipset family and obtains an `nvkm_engine`-derived instance for display engine channels, events, and GSP display objects. Runtime behavior is supplied by the implementation-specific function tables named by the structs in this header.

## Dependencies
- Includes: `<core/engine.h>`, `<core/object.h>`, `<core/event.h>`, `<subdev/gsp.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by NVKM device construction tables and engine implementations. Constructor prototypes such as `nv04_disp_new`, `nv50_disp_new`, `g84_disp_new`, `gt200_disp_new`, `g94_disp_new`, `mcp77_disp_new`, `gt215_disp_new`, `mcp89_disp_new`, `gf119_disp_new`, `gk104_disp_new` are selected by chipset family and return `struct nvkm_engine` or a derived engine object to the core device graph.

## Risks
Constructor signatures and embedded base structs are ABI-like within NVKM. A wrong `enum nvkm_subdev_type`, instance number, or returned object type can attach display engine channels, events, and GSP display objects to the wrong slot in the device graph and break runtime dispatch.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_disp_new`, `nv50_disp_new`, `g84_disp_new`, `gt200_disp_new`, `g94_disp_new`, `mcp77_disp_new`, `gt215_disp_new`, `mcp89_disp_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
