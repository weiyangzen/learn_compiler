# Research: sources/linux/drivers/infiniband/hw/irdma/hmc.c

## Purpose
`hmc.c` implements host memory context (HMC) backing-store management for IRDMA hardware objects. It maps object ranges to segment descriptors (SDs) and page descriptors (PDs), allocates coherent DMA memory for direct or paged backing pages, programs SD updates through the CQP path, and tears those mappings back down. The file is the allocator/programmer behind the HMC object creation and deletion calls used by the control hardware initialization path.

## Important APIs/Data Structures
- `irdma_sc_create_hmc_obj()` allocates SD and PD backing for a typed HMC object range.
- `irdma_sc_del_hmc_obj()` removes object backing, invalidates PD state where needed, and frees SD/PD memory.
- `irdma_hmc_sd_one()` programs or clears one SD through `dev->cqp->process_cqp_sds`.
- `irdma_add_sd_table_entry()`, `irdma_add_pd_table_entry()`, `irdma_remove_pd_bp()`, `irdma_prep_remove_sd_bp()`, and `irdma_prep_remove_pd_page()` are the lower-level SD/PD lifecycle primitives.
- The file operates on `struct irdma_hmc_info`, `struct irdma_hmc_sd_entry`, `struct irdma_hmc_pd_table`, `struct irdma_hmc_pd_entry`, and `struct irdma_update_sds_info` from `hmc.h`.

## Control Flow
Object creation validates the requested object range, computes SD and PD limits from FPM base/size/count values, allocates SD entries, allocates PD pages for paged SDs, marks newly added SD indexes, then calls `irdma_hmc_finish_add_sd_reg()` to batch-program SDs through `irdma_hmc_sd_grp()`. SD programming batches up to `IRDMA_MAX_SD_ENTRIES`.

Object deletion first removes individual PD backing pages for paged SDs, then scans SDs for direct or paged entries that can be invalidated. `irdma_finish_del_sd_reg()` optionally clears SDs in hardware for privileged non-reset paths and then frees coherent SD/PD-page memory. Reference counts on direct backing pages and PD backing pages prevent premature removal.

## Dependencies
The implementation depends on `hmc.h` for HMC types and constants, `irdma.h` register bit definitions via included headers, `osdep.h` DMA wrappers/types, `protos.h` CQP callbacks, and Linux DMA allocation APIs. It calls `to_ibdev()`, `dma_alloc_coherent()`, `dma_free_coherent()`, `writel()`, and `FIELD_PREP()`.

## Integration Points
`hw.c` calls these APIs from HMC setup and teardown. `pble.c` reuses SD/PD primitives to allocate PBLE backing within the HMC PBLE object. Generation-specific hardware files provide the register mappings used by `dev->hw_regs[IRDMA_PFHMC_PDINV]` and the CQP SD programming path.

## Risks
SD/PD reference counts are central: a missed increment or decrement can leak pages, double-free coherent memory, or leave stale HMC mappings. `irdma_remove_pd_bp()` invalidates PF HMC PD cache using `idx` as the PD field after deriving `rel_pd_idx`, which makes caller/index semantics important. Error paths in `irdma_sc_create_hmc_obj()` partially roll back allocations but rely on valid SD entry type state.

## Test/Build Signals
Build coverage should catch missing HMC type definitions, CQP callback signatures, and register macros. Runtime signals are init failures during HMC object creation, debug lines for invalid ranges or CQP SD programming failures, and reset/unload paths exercising `irdma_sc_del_hmc_obj()` without leaks or stale CE/AE errors.
