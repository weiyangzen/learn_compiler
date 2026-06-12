# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/acr.h

## Purpose
This NVKM subdevice header declares the public interface for authenticated code region firmware loading and Falcon bootstrapping. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_acr`, `nvkm_acr_func`, `nvkm_subdev`, `list_head`, `nvkm_memory`, `nvkm_vmm`, `nvkm_acr_lsf`, `firmware`, `nvkm_device`, `nvkm_acr_lsfw`, `nvkm_acr_lsf_func`, `nvkm_falcon`, `nvkm_blob`.
- Enums: `nvkm_acr_lsf_id`, `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_acr_lsf_id`, `nvkm_acr_managed_falcon`, `nvkm_acr_bootstrap_falcons`, `gm200_acr_new`, `gm20b_acr_new`, `gp102_acr_new`, `gp108_acr_new`, `gp10b_acr_new`, `gv100_acr_new`, `tu102_acr_new`, `ga102_acr_new`, `nvkm_acr_lsfw_load_sig_image_desc`, `nvkm_acr_lsfw_load_sig_image_desc_v1`, `nvkm_acr_lsfw_load_sig_image_desc_v2`, `nvkm_acr_lsfw_load_bl_inst_data_sig`, `nvkm_acr_lsfw_load_bl_sig_net`.
- Macros/constants: `__NVKM_ACR_H__`, `nvkm_acr`, `NVKM_ACR_LSF_LOAD_CODE_AT_0`, `NVKM_ACR_LSF_DMACTL_REQ_CTX`, `NVKM_ACR_LSF_FORCE_PRIV_LOAD`.

## Control Flow
This header defines subdevice lifecycle and helper operations for authenticated code region firmware loading and Falcon bootstrapping. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/falcon.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need authenticated code region firmware loading and Falcon bootstrapping. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when authenticated code region firmware loading and Falcon bootstrapping may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `gm200_acr_new`, `gm20b_acr_new`, `gp102_acr_new`, `gp108_acr_new`, `gp10b_acr_new`, `gv100_acr_new`, `tu102_acr_new`, `ga102_acr_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
