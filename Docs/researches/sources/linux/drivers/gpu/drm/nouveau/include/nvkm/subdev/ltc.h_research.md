# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/ltc.h

## Purpose
This NVKM subdevice header declares the public interface for L2 cache/tag/ZBC management and flush/invalidate operations. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_ltc`, `nvkm_ltc_func`, `nvkm_subdev`, `mutex`, `nvkm_memory`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_ltc_tags_clear`, `nvkm_ltc_zbc_color_get`, `nvkm_ltc_zbc_depth_get`, `nvkm_ltc_zbc_stencil_get`, `nvkm_ltc_invalidate`, `nvkm_ltc_flush`, `gf100_ltc_new`, `gk104_ltc_new`, `gm107_ltc_new`, `gm200_ltc_new`, `gp100_ltc_new`, `gp102_ltc_new`, `gp10b_ltc_new`, `ga102_ltc_new`.
- Macros/constants: `__NVKM_LTC_H__`, `NVKM_LTC_MAX_ZBC_COLOR_CNT`, `NVKM_LTC_MAX_ZBC_DEPTH_CNT`.

## Control Flow
This header defines subdevice lifecycle and helper operations for L2 cache/tag/ZBC management and flush/invalidate operations. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/mm.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need L2 cache/tag/ZBC management and flush/invalidate operations. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when L2 cache/tag/ZBC management and flush/invalidate operations may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `gf100_ltc_new`, `gk104_ltc_new`, `gm107_ltc_new`, `gm200_ltc_new`, `gp100_ltc_new`, `gp102_ltc_new`, `gp10b_ltc_new`, `ga102_ltc_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
