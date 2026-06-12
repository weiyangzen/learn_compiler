# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/mc.h

## Purpose
This NVKM subdevice header declares the public interface for master control engine gating, reset, and interrupt masks. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_mc`, `nvkm_mc_func`, `nvkm_subdev`, `nvkm_intr`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_mc_enable`, `nvkm_mc_disable`, `nvkm_mc_enabled`, `nvkm_mc_reset`, `nvkm_mc_intr_mask`, `nvkm_mc_unk260`, `nv04_mc_new`, `nv11_mc_new`, `nv17_mc_new`, `nv44_mc_new`, `nv50_mc_new`, `g84_mc_new`, `g98_mc_new`, `gt215_mc_new`, `gf100_mc_new`, `gk104_mc_new`, `gk20a_mc_new`, `gp100_mc_new`, `gp10b_mc_new`, `ga100_mc_new`.
- Macros/constants: `__NVKM_MC_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for master control engine gating, reset, and interrupt masks. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need master control engine gating, reset, and interrupt masks. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when master control engine gating, reset, and interrupt masks may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_mc_new`, `nv11_mc_new`, `nv17_mc_new`, `nv44_mc_new`, `nv50_mc_new`, `g84_mc_new`, `g98_mc_new`, `gt215_mc_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
