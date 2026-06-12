# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/fb.h

## Purpose
This NVKM subdevice header declares the public interface for framebuffer, VRAM RAM manager, tiling, and memory unlock support. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_fb_tile`, `nvkm_mm_node`, `nvkm_fb`, `nvkm_fb_func`, `nvkm_subdev`, `nvkm_falcon_fw`, `page`, `nvkm_ram`, `mutex`, `nvkm_mm`, `nvkm_memory`, `nvkm_device`, `nvkm_ram_data`, `list_head`, `nvbios_ramcfg`, `nvkm_ram_func`.
- Enums: `nvkm_subdev_type`, `nvkm_ram_type`.
- Functions/prototypes: `nvkm_fb_vidmem_size`, `nvkm_fb_mem_unlock`, `nvkm_fb_tile_init`, `nvkm_fb_tile_fini`, `nvkm_fb_tile_prog`, `nv04_fb_new`, `nv10_fb_new`, `nv1a_fb_new`, `nv20_fb_new`, `nv25_fb_new`, `nv30_fb_new`, `nv35_fb_new`, `nv36_fb_new`, `nv40_fb_new`, `nv41_fb_new`, `nv44_fb_new`, `nv46_fb_new`, `nv47_fb_new`, `nv49_fb_new`, `nv4e_fb_new`, `nv50_fb_new`, `g84_fb_new`, `gt215_fb_new`, `mcp77_fb_new`.
- Macros/constants: `__NVKM_FB_H__`, `NV_MEM_ACCESS_RO`, `NV_MEM_ACCESS_WO`, `NV_MEM_ACCESS_RW`, `NV_MEM_ACCESS_SYS`, `NV_MEM_ACCESS_VM`, `NV_MEM_ACCESS_NOSNOOP`, `NV_MEM_TARGET_VRAM`, `NV_MEM_TARGET_PCI`, `NV_MEM_TARGET_PCI_NOSNOOP`, `NV_MEM_TARGET_VM`, `NV_MEM_TARGET_GART`, `NVKM_RAM_TYPE_VM`, `NV_MEM_COMP_VM`, `NVKM_RAM_MM_SHIFT`, `NVKM_RAM_MM_ANY`, `NVKM_RAM_MM_NORMAL`, `NVKM_RAM_MM_NOMAP`.

## Control Flow
This header defines subdevice lifecycle and helper operations for framebuffer, VRAM RAM manager, tiling, and memory unlock support. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<core/falcon.h>`, `<core/mm.h>`, `<subdev/bios.h>`, `<subdev/bios/ramcfg.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need framebuffer, VRAM RAM manager, tiling, and memory unlock support. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when framebuffer, VRAM RAM manager, tiling, and memory unlock support may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_fb_new`, `nv10_fb_new`, `nv1a_fb_new`, `nv20_fb_new`, `nv25_fb_new`, `nv30_fb_new`, `nv35_fb_new`, `nv36_fb_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
