# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/mmu.h

## Purpose
This NVKM subdevice header declares the public interface for VMM creation, virtual address allocation, mapping, unmapping, and memory flags. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvkm_vma`, `list_head`, `rb_node`, `nvkm_memory`, `nvkm_tags`, `nvkm_vmm`, `nvkm_vmm_func`, `nvkm_mmu`, `kref`, `mutex`, `nvkm_vmm_pt`, `rb_root`, `nvkm_gsp_client`, `nvkm_gsp_device`, `nvkm_gsp_object`, `nvkm_device`, `lock_class_key`, `nvkm_vmm_map`, `nvkm_mm_node`, `scatterlist`.
- Enums: `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_vmm_new`, `nvkm_vmm_unref`, `nvkm_vmm_boot`, `nvkm_vmm_join`, `nvkm_vmm_part`, `nvkm_vmm_get`, `nvkm_vmm_put`, `nvkm_vmm_map`, `nvkm_vmm_unmap`, `nv04_mmu_new`, `nv41_mmu_new`, `nv44_mmu_new`, `nv50_mmu_new`, `g84_mmu_new`, `mcp77_mmu_new`, `gf100_mmu_new`, `gk104_mmu_new`, `gk20a_mmu_new`, `gm200_mmu_new`, `gm20b_mmu_new`, `gp100_mmu_new`, `gp10b_mmu_new`, `gv100_mmu_new`, `tu102_mmu_new`.
- Macros/constants: `__NVKM_MMU_H__`, `NVKM_VMA_PAGE_NONE`, `NVKM_MEM_VRAM`, `NVKM_MEM_HOST`, `NVKM_MEM_COMP`, `NVKM_MEM_DISP`, `NVKM_MEM_KIND`, `NVKM_MEM_MAPPABLE`, `NVKM_MEM_COHERENT`, `NVKM_MEM_UNCACHED`.

## Control Flow
This header defines subdevice lifecycle and helper operations for VMM creation, virtual address allocation, mapping, unmapping, and memory flags. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<subdev/gsp.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need VMM creation, virtual address allocation, mapping, unmapping, and memory flags. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when VMM creation, virtual address allocation, mapping, unmapping, and memory flags may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_vmm_new`, `nv04_mmu_new`, `nv41_mmu_new`, `nv44_mmu_new`, `nv50_mmu_new`, `g84_mmu_new`, `mcp77_mmu_new`, `gf100_mmu_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
