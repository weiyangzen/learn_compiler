# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gr.c

## Purpose
Implements r570 graphics RM API support for GPC/TPC masks, GR context/ZCULL discovery, and a TU10x scrubber channel workaround.

## Important APIs/data structures
Exports `r570_gr` as `struct nvkm_rm_api_gr` and helper functions `r570_gr_tpc_mask()` and `r570_gr_gpc_mask()`. Uses `NV2080_CTRL_INTERNAL_STATIC_GR_GET_CONTEXT_BUFFERS_INFO_PARAMS`, `NV2080_CTRL_GR_GET_ZCULL_INFO_PARAMS`, scrubber fields in `struct r535_gr`, VMM objects, context buffers, and RM channel/3D object handles.

## Control flow
Mask helpers read RM controls from the internal subdevice. Context discovery reads static GR buffer sizes, records them through r535 helpers, extracts ZCULL context size/alignment, then reads detailed ZCULL geometry. Scrubber init only runs on selected TU10x chipsets: it allocates a CHID, instance memory, VMM/VASpace, GPFIFO channel, promotes GR context buffers, allocates a 3D object, and sends the RM scrubber init control. Fini tears down RM objects, VMM mappings, memory, and RM scrubber state.

## Dependencies
Depends on RM GR interfaces, MMU, FIFO/CHID, GR internals, `nvrm/gr.h`, `nvrm/engine.h`, and r535 VMM/GR helper functions.

## Integration points
The r570 GR API table supplies context-buffer/ZCULL discovery and scrubber lifecycle to generic Nouveau GR setup. It calls r570 FIFO channel allocation through `rm->api->fifo`.

## Risks
Scrubber setup has many partial-allocation failure paths and TU10x chipset gating. Context buffer IDs and ZCULL fields are ABI-sensitive. CHID allocation must be released by surrounding cleanup if ownership extends beyond this file.

## Test/build signals
Build signal is successful r570 GR compilation. Runtime signals include populated GPC/TPC/ZCULL info, successful scrubber init on TU10x, successful GR object allocation, and clean scrubber fini.
