# Research: sources/linux/drivers/gpu/drm/msm/adreno/a2xx_gpummu.c

## Purpose

This file implements the simple A2xx GPU-side MMU backend used instead of a system IOMMU/SMMU path. It allocates a contiguous page table, maps scatter-gather DMA pages into A2xx page table entries, invalidates the GPU MMU after mapping changes, and exposes the page-table base and translation-error address to A2xx hardware initialization.

## Important APIs/Data Structures

- `struct a2xx_gpummu` embeds `struct msm_mmu`, stores the owning `msm_gpu`, the DMA address of the page table, and the CPU pointer to the page table.
- `GPUMMU_VA_START`, `GPUMMU_VA_RANGE`, `GPUMMU_PAGE_SIZE`, and `TABLE_SIZE` define the supported GPU virtual address aperture and 4 KiB page-table layout.
- `a2xx_gpummu_map()` translates an `sg_table` into table entries with simple read/write permission bits.
- `a2xx_gpummu_unmap()` clears page table entries for a range.
- `a2xx_gpummu_destroy()` frees the contiguous table allocation.
- `a2xx_gpummu_params()` returns the page-table base and a 32-byte aligned translation-error scratch address immediately after the table.

## Control Flow

`a2xx_gpummu_new()` allocates the wrapper, allocates a zeroed contiguous DMA buffer sized as page table plus 32 bytes, stores the GPU pointer, and initializes the embedded `msm_mmu` with `MSM_MMU_GPUMMU`. Mapping computes the page-table index from `(iova - GPUMMU_VA_START) / 4 KiB`, walks the DMA pages in the provided scatter-gather table, writes physical DMA addresses plus protection bits, then invalidates all MMU/TC state through `REG_A2XX_MH_MMU_INVALIDATE`. Unmapping similarly clears entries and invalidates. `detach` is a no-op because this backend has no external IOMMU attachment state.

## Dependencies

The implementation depends on Linux DMA mapping APIs, scatter-gather DMA page iteration, `msm_mmu` function contracts, A2xx MH MMU registers, and `gpu_write()` from the Adreno/MSM GPU layer. It assumes mappings passed through the higher GEM/VM layer are page-aligned to its fixed 4 KiB page size and begin within the hard-coded A2xx aperture.

## Integration Points

`a2xx_gpu.c` creates this MMU in `a2xx_create_vm()` and consumes `a2xx_gpummu_params()` during `a2xx_hw_init()` to program `REG_A2XX_MH_MMU_PT_BASE` and `REG_A2XX_MH_MMU_TRAN_ERROR`. The common GEM VM layer calls the `msm_mmu_funcs` methods for map/unmap/destroy. GPU page faults are later reported by A2xx MH interrupt handling.

## Risks

There is little bounds checking in map/unmap: invalid IOVAs or lengths outside the configured VA range would index beyond the allocated table if not filtered by callers. `WARN_ON(off != 0)` does not reject nonzero offsets, so partial SG offsets are not handled. Every map/unmap immediately invalidates the full MMU/TC, which is simple but can be expensive. The page table is allocated with `DMA_ATTR_FORCE_CONTIGUOUS`; allocation failure or platform DMA constraints can prevent GPU initialization.

## Test/Build Signals

Build coverage requires the current `msm_mmu_funcs` signature and A2xx register definitions. Runtime validation includes successful VM creation, GEM buffer map/unmap operations, absence of A2xx MH MMU page-fault interrupts during normal submits, and correct cleanup through `a2xx_gpummu_destroy()`. Fault tests should verify that unmapped GPU addresses trip A2xx MH fault reporting without corrupting the page table.
