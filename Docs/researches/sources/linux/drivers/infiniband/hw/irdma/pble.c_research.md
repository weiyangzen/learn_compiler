# Research: sources/linux/drivers/infiniband/hw/irdma/pble.c

## Purpose
`pble.c` manages PBLE (page-based list entry) resources inside the HMC PBLE address range. It grows PBLE backing storage by adding HMC SD/PD pages, allocates PBLE ranges as level-1 or level-2 lists, maps virtual AEQ memory through PBLEs, tracks allocation statistics, and returns PBLE ranges to the PBLE resource manager.

## Important APIs/Data Structures
- `irdma_hmc_init_pble()` initializes `struct irdma_hmc_pble_rsrc` from the HMC PBLE object.
- `irdma_get_pble()` allocates PBLEs and may grow the backing memory by calling `add_pble_prm()`.
- `irdma_free_pble()` returns level-1 or level-2 allocations.
- `irdma_destroy_pble_prm()` frees all PBLE chunks during teardown.
- Internal helpers `add_sd_direct()`, `add_bp_pages()`, `get_lvl1_pble()`, `get_lvl2_pble()`, and `free_lvl2()` implement backing and list-level behavior.

## Control Flow
Initialization aligns the PBLE FPM base to a 4 KiB boundary, computes unallocated PBLE count, initializes locks/lists, and adds the first PBLE chunk. `add_pble_prm()` chooses direct SD backing when possible or paged SD backing otherwise, adds SD/PD table entries through HMC helpers, registers memory with the PBLE PRM bitmap layer, programs the SD if required, advances `next_fpm_addr`, and links the chunk.

Allocation first tries existing chunks for a level-1 allocation. If level 1 fails and the request allows/needs level 2, it allocates a root PBLE array and leaf PBLE ranges, writing leaf indexes into the root. If existing memory cannot satisfy the request, `irdma_get_pble()` adds more SD-backed PBLE memory and retries.

## Dependencies
The file includes `osdep.h`, `hmc.h`, `defs.h`, `type.h`, `protos.h`, and `pble.h`. It depends on HMC functions from `hmc.c` and PBLE bitmap/page primitives declared in `pble.h` (`irdma_prm_add_pble_mem()`, `irdma_prm_get_pbles()`, `irdma_prm_return_pbles()`, `irdma_pble_get_paged_mem()`, and `irdma_pble_free_paged_mem()`), whose implementations are outside this listed file set.

## Integration Points
`hw.c` calls `irdma_hmc_init_pble()` after CEQ setup and before AEQ setup; virtual AEQ allocation uses `irdma_get_pble()` and `irdma_free_pble()`. HMC SD/PD state is shared with `hmc.c`, and generation capabilities affect direct-versus-paged backing decisions.

## Risks
Level-2 allocation has multiple partial-failure paths and must return root/leaf ranges correctly. Direct-versus-paged SD selection depends on alignment, page count, privilege, and hardware generation. PBLE accounting (`unallocated_pble`, `next_fpm_addr`, stats) must stay consistent with HMC programming or later memory registration and AEQ mapping can fail.

## Test/Build Signals
Build coverage should catch missing PBLE primitive definitions and HMC prototype drift. Runtime signals include PBLE init during control setup, virtual AEQ fallback success on gen2, allocation/free stress for level-1 and level-2 PBLEs, and clean teardown with no remaining chunks.
