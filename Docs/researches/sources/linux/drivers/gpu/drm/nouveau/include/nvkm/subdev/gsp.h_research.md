# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/gsp.h

## Purpose
This NVKM subdevice header declares the public interface for GSP firmware/RM state, RPC helpers, RM object allocation, and events. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_gsp`, `nvkm_gsp_mem`, `device`, `nvkm_gsp_radix3`, `sg_table`, `nvkm_device`, `nvkm_gsp_event`, `nvkm_gsp_func`, `nvkm_subdev`, `nvkm_falcon`, `firmware`, `nvkm_falcon_fw`, `nvkm_firmware`, `nvkm_gsp_cmdq`, `mutex`, `nvkm_gsp_msgq`, `nvkm_gsp_msgq_ntfy`, `work_struct`, `nvkm_gsp_client`, `nvkm_gsp_object`.
- Enums: `nvkm_gsp_rpc_reply_policy`, `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_gsp_mem_ctor`, `nvkm_gsp_mem_dtor`, `nvkm_gsp_sg`, `nvkm_gsp_sg_free`, `nvkm_gsp_rm`, `nvkm_gsp_rpc_get`, `nvkm_gsp_rpc_push`, `nvkm_gsp_rpc_rd`, `nvkm_gsp_rpc_wr`, `nvkm_gsp_rpc_done`, `nvkm_gsp_rm_ctrl_get`, `nvkm_gsp_rm_ctrl_push`, `nvkm_gsp_rm_ctrl_rd`, `nvkm_gsp_rm_ctrl_wr`, `nvkm_gsp_rm_ctrl_done`, `nvkm_gsp_rm_alloc_get`, `nvkm_gsp_rm_alloc_push`, `nvkm_gsp_rm_alloc_wr`, `nvkm_gsp_rm_alloc_done`, `nvkm_gsp_rm_alloc`, `nvkm_gsp_rm_free`, `nvkm_gsp_client_ctor`, `nvkm_gsp_client_dtor`, `nvkm_gsp_device_ctor`.
- Macros/constants: `__NVKM_GSP_H__`, `nvkm_gsp`, `GSP_PAGE_SHIFT`, `GSP_PAGE_SIZE`.

## Control Flow
This header defines subdevice lifecycle and helper operations for GSP firmware/RM state, RPC helpers, RM object allocation, and events. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/falcon.h>`, `<core/firmware.h>`, `<linux/debugfs.h>`, `<rm/rm.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need GSP firmware/RM state, RPC helpers, RM object allocation, and events. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when GSP firmware/RM state, RPC helpers, RM object allocation, and events may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `gv100_gsp_new`, `tu102_gsp_new`, `tu116_gsp_new`, `ga100_gsp_new`, `ga102_gsp_new`, `gh100_gsp_new`, `ad102_gsp_new`, `gb100_gsp_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
