# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_hmc.h

## Purpose

`i40e_hmc.h` defines the generic Hardware Memory Cache (HMC) bookkeeping layer used by i40e LAN context setup. It models segment descriptors (SDs), page descriptors (PDs), backing pages, HMC object metadata, and the register programming macros that publish or invalidate PF HMC descriptor state in hardware.

## Important APIs/Data Structures

- Constants:
  - `I40E_HMC_MAX_BP_COUNT` is 512 backing pages per SD.
  - `I40E_HMC_PD_CNT_IN_SD` is 512 PD entries per SD.
  - `I40E_HMC_DIRECT_BP_SIZE` is 2 MiB.
  - `I40E_HMC_PAGED_BP_SIZE` and `I40E_HMC_PD_BP_BUF_ALIGNMENT` are 4 KiB.
- `enum i40e_sd_entry_type` distinguishes invalid, paged, and direct segment descriptors.
- `struct i40e_hmc_obj_info` stores an HMC resource base, maximum capacity, requested count, and object size.
- `struct i40e_hmc_bp` stores one backing page DMA allocation plus SD/PD index and refcount.
- `struct i40e_hmc_pd_entry` tracks one PD entry, including whether its resource page was externally supplied.
- `struct i40e_hmc_pd_table` owns the DMA PD page and software array of 512 `i40e_hmc_pd_entry` records.
- `struct i40e_hmc_sd_entry` stores either a PD table or a direct backing page.
- `struct i40e_hmc_sd_table` owns the software SD array and table refcount.
- `struct i40e_hmc_info` is the top-level HMC state with signature, function id, object array, and SD table.
- Public functions declared here allocate and remove SD, PD, and backing-page state: `i40e_add_sd_table_entry`, `i40e_add_pd_table_entry`, `i40e_remove_pd_bp`, `i40e_prep_remove_sd_bp`, `i40e_remove_sd_bp_new`, `i40e_prep_remove_pd_page`, and `i40e_remove_pd_page_new`.

## Control Flow

The header supplies control-flow building blocks rather than standalone runtime logic:

1. LAN setup computes object FPM offsets and counts.
2. `I40E_FIND_SD_INDEX_LIMIT` and `I40E_FIND_PD_INDEX_LIMIT` translate an object range into SD/PD ranges by dividing FPM byte offsets by direct or paged backing-page sizes.
3. C helpers allocate DMA pages and update software entries.
4. `I40E_SET_PF_SD_ENTRY` writes high address, low address/type/count/valid bits, then the SD command register.
5. Removal helpers clear valid bits with `I40E_CLEAR_PF_SD_ENTRY` or invalidate PD cache entries with `I40E_INVALIDATE_PF_HMC_PD`.

## Dependencies

- Includes `<linux/wordpart.h>` for upper/lower word helpers.
- Includes `i40e_alloc.h` for `struct i40e_dma_mem` and `struct i40e_virt_mem`.
- Includes `i40e_io.h` for `wr32`.
- Includes `i40e_register.h` for PF HMC register offsets and bit shifts.
- Forward-declares `struct i40e_hw`; implementations use the full definition from `i40e_type.h`.

## Integration Points

- `i40e_hmc.c` implements the generic allocation/removal functions declared here.
- `i40e_lan_hmc.h` extends this generic layer with LAN queue/FCoE resource types and queue context structures.
- `i40e_lan_hmc.c` uses the object metadata, SD/PD range macros, descriptor programming macros, and removal helpers to configure and tear down LAN HMC state.
- Queue context programming later resolves HMC object virtual addresses from these SD/PD/backing-page records.

## Risks

- Refcount macros are raw increments/decrements with no underflow protection or locking; callers must serialize HMC lifecycle correctly.
- The SD/PD range macros assume object metadata is valid and `cnt` is nonzero; invalid ranges can produce off-by-one or out-of-table accesses if callers skip validation.
- PF-only macros program PF HMC registers. The implementation rejects non-PF removal in the `_new` helpers, but the macros themselves do not enforce function type.
- Direct mode requires enough contiguous DMA memory for the requested direct backing page size, so allocation failures are expected on fragmented systems.
- Correct hardware behavior depends on address alignment and DMA zeroing assumptions enforced by allocator callers.

## Test/Build Signals

- Build signals include successful compilation of HMC users and register macro expansion.
- Runtime signals include successful `i40e_init_lan_hmc`, `i40e_configure_lan_hmc`, queue context setup, and clean `i40e_shutdown_lan_hmc`.
- Error-path testing should exercise bad indices, allocation failures, direct-to-paged fallback, and removal while refcounts are nonzero.
