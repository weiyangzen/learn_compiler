# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_hmc.c

## Purpose

`i40e_hmc.c` implements generic HMC memory allocation and teardown primitives. It allocates segment descriptor entries, page descriptor tables, backing pages, tracks software refcounts, updates PD contents, invalidates hardware caches, and frees DMA/virtual memory when references drop to zero.

## Important APIs/Data Structures

- `i40e_add_sd_table_entry()` allocates an SD entry in direct or paged mode. Direct mode allocates a backing page of caller-provided size; paged mode allocates a 4 KiB PD page plus a virtual array of 512 PD bookkeeping entries.
- `i40e_add_pd_table_entry()` allocates or attaches one 4 KiB backing page for a PD entry, writes the page descriptor value into the DMA PD page, and marks the software entry valid.
- `i40e_remove_pd_bp()` decrements a paged backing-page refcount, clears the PD entry, invalidates the PF HMC PD cache, and frees the DMA backing page unless it was caller supplied.
- `i40e_prep_remove_sd_bp()` and `i40e_prep_remove_pd_page()` perform refcount checks and mark software SD state invalid.
- `i40e_remove_sd_bp_new()` and `i40e_remove_pd_page_new()` clear the hardware SD entry and free the direct backing page or PD page.
- Shared structures are from `i40e_hmc.h`: `i40e_hmc_info`, `i40e_hmc_sd_entry`, `i40e_hmc_pd_table`, `i40e_hmc_pd_entry`, and `i40e_hmc_bp`.

## Control Flow

Allocation is split by HMC address model:

1. A LAN-level caller validates object ranges and calls `i40e_add_sd_table_entry()` for each needed SD.
2. If the SD is direct, the function allocates direct DMA storage, initializes `sd_entry->u.bp`, and later callers publish it to hardware.
3. If the SD is paged, the function allocates a PD page and a software PD-entry array.
4. For paged SDs, callers then call `i40e_add_pd_table_entry()` for each needed PD index. It allocates a backing page, writes `page->pa | 0x1` into the PD page at the relative index, and increments PD/backing-page refcounts.

Removal reverses that flow:

1. `i40e_remove_pd_bp()` decrements one PD backing-page refcount and exits early if still referenced.
2. When the count reaches zero, it clears software validity, decrements the PD table refcount, zeroes the PD descriptor, invalidates hardware PD cache, and frees owned DMA memory.
3. SD removal is prepared with a refcount decrement helper that can return `-EBUSY`.
4. The `_new` removal helpers require `is_pf`, clear the PF hardware SD entry, and free the SD-level DMA allocation.

## Dependencies

- Includes `i40e_alloc.h` for DMA and virtual memory allocation/free helpers.
- Includes `i40e_debug.h` for `hw_dbg`.
- Includes `i40e_hmc.h` for HMC structures, refcount macros, and register macros.
- Includes `i40e_type.h` for `struct i40e_hw`.
- Uses Linux error codes such as `-EINVAL`, `-EBUSY`, and `-EOPNOTSUPP`.

## Integration Points

- Called by `i40e_lan_hmc.c` during LAN HMC object creation and deletion.
- Hardware-visible updates are completed through `I40E_SET_PF_SD_ENTRY`, `I40E_CLEAR_PF_SD_ENTRY`, and `I40E_INVALIDATE_PF_HMC_PD` defined in `i40e_hmc.h`.
- Queue context code depends on the virtual addresses stored in these backing-page records.
- Resource pages can be caller-supplied via `i40e_add_pd_table_entry(..., rsrc_pg)`, which changes ownership: `i40e_remove_pd_bp()` does not free externally supplied pages.

## Risks

- The code assumes caller validation for many lifecycle relationships. For example, `i40e_prep_remove_sd_bp()` indexes `sd_entry[idx]` without its own bounds check.
- Refcount operations are not atomic and have no underflow checks; incorrect create/delete balancing can corrupt lifecycle state.
- `i40e_add_sd_table_entry()` increments direct backing-page refcount even when reusing an existing direct SD; deletion must match this exactly.
- If paged SD allocation succeeds but software PD-entry allocation fails, only the temporary DMA allocation is freed in this function; callers must avoid treating the SD as valid.
- Hardware invalidation uses PF-only registers and returns `-EOPNOTSUPP` for non-PF removal helpers.

## Test/Build Signals

- Build should catch structure and prototype drift against `i40e_hmc.h` and `i40e_alloc.h`.
- Runtime probe/configuration validates normal allocation paths.
- Fault injection on `i40e_allocate_dma_mem()` and `i40e_allocate_virt_mem()` would exercise cleanup paths.
- Teardown tests should verify no DMA memory leaks, no refcount underflow, and successful repeated setup/shutdown.
- Hardware tests should confirm PD invalidation and SD clear operations prevent stale queue contexts after teardown.
