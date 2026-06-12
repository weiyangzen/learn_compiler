# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/bar.h

## Purpose
This NVKM subdevice header declares the public interface for BAR1/BAR2 virtual mappings and flush/reset operations. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_vma`, `nvkm_bar`, `nvkm_bar_func`, `nvkm_subdev`, `nvkm_memory`, `nvkm_vmm`, `nvkm_device`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_bar_bar1_reset`, `nvkm_bar_bar2_init`, `nvkm_bar_bar2_fini`, `nvkm_bar_bar2_reset`, `nvkm_bar_flush`, `nv50_bar_new`, `g84_bar_new`, `gf100_bar_new`, `gk20a_bar_new`, `gm107_bar_new`, `gm20b_bar_new`, `tu102_bar_new`.
- Macros/constants: `__NVKM_BAR_H__`.

## Control Flow
This header defines subdevice lifecycle and helper operations for BAR1/BAR2 virtual mappings and flush/reset operations. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need BAR1/BAR2 virtual mappings and flush/reset operations. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when BAR1/BAR2 virtual mappings and flush/reset operations may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv50_bar_new`, `g84_bar_new`, `gf100_bar_new`, `gk20a_bar_new`, `gm107_bar_new`, `gm20b_bar_new`, `tu102_bar_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
