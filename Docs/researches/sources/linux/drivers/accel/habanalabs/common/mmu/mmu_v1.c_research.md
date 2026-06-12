# Research: sources/linux/drivers/accel/habanalabs/common/mmu/mmu_v1.c

## Purpose
This file implements the version-1 MMU backend used for Goya, Gaudi, and Gaudi Secure according to the common dispatcher. It provides device-resident page-table operations, optional DRAM default-page mapping, and v1-specific TLB walk semantics.

## Important APIs and Data Structures
- `hl_mmu_v1_set_funcs`: installs the v1 backend into `struct hl_mmu_funcs`.
- `hl_mmu_v1_ctx_init`, `hl_mmu_v1_ctx_fini`: initialize and drain the per-context shadow-hash used by DR page tables.
- `hl_mmu_v1_map`, `hl_mmu_v1_unmap`: core v1 mapping and teardown routines.
- `hl_mmu_v1_get_tlb_info`: hardware-facing TLB walk helper for diagnostics.
- `dram_default_mapping_init`, `dram_default_mapping_fini`: optional per-context DRAM zero/default-page setup for non-kernel ASIDs.
- `get_hop_pte_addr`: local helper that calculates the shadow PTE address from hop geometry.
- `ctx->mmu_shadow_hash` and `ctx->dram_default_hops`: key per-context structures managed by this file.

## Control Flow
- Context init hashes `ctx->mmu_shadow_hash` and then optionally prebuilds a DRAM default mapping. That mapping allocates hop1, hop2, and many hop3 tables, connects them to HOP0, and fills every final PTE with `mmu_dram_default_page_addr | LAST_MASK | PAGE_PRESENT_MASK`.
- DRAM default teardown reverses that process: it rewrites hop3 PTEs to zero, decrements hop reference counts, clears intermediate entries, frees the backing HOPs, and flushes.
- `hl_mmu_v1_map` decides whether the request is DRAM, normal host, or host huge-page mapping. DRAM and huge PMMU mappings use one fewer hop than normal PMMU mappings.
- During map, the function walks or allocates successive HOPs using common DR helpers. It rejects overwriting existing mappings; for DRAM default-page mode it specifically requires the existing terminal PTE to still point at the default page and forbids allocating new intermediate HOPs.
- Once the terminal slot is validated, it writes the final PTE, backfills newly allocated intermediate PTEs, and increments per-HOP PTE reference counts.
- `hl_mmu_v1_unmap` walks the same shadow hierarchy. For DRAM default-page mode, it does not clear the terminal PTE entirely; it restores the default-page PTE and decrements the HOP3 reference count. Outside that mode, it clears the terminal PTE and recursively frees empty HOPs upward.
- `hl_mmu_v1_get_tlb_info` reads physical PTEs from hardware through `asic_funcs->read_pte`, detects whether the mapping terminated early with a huge-page marker, and reports the used hops.
- `swap_in` and `swap_out` are stubs in this backend.

## Dependencies
- Includes the shared driver header plus `mmu_general.h`.
- Relies on DR helper functions from `mmu.c`: `hl_mmu_dr_get_hop0_addr`, `hl_mmu_dr_alloc_hop`, `hl_mmu_dr_free_hop`, `hl_mmu_dr_write_pte`, `hl_mmu_dr_write_final_pte`, `hl_mmu_dr_clear_pte`, `hl_mmu_dr_get_pte`, `hl_mmu_dr_put_pte`, `hl_mmu_dr_flush`, and `hl_mmu_get_hop_pte_phys_addr`.
- Depends on `asic_fixed_properties` for hop layout, DRAM default-page settings, MMU address ranges, and page sizes.
- Uses kernel hash-table helpers and standard allocation APIs.

## Integration Points
- Selected by `hl_mmu_if_set_funcs` for `ASIC_GOYA`, `ASIC_GAUDI`, and `ASIC_GAUDI_SEC`.
- Shares the generic lifecycle and locking discipline imposed by `mmu.c`.
- DRAM default-page support integrates with higher-level memory-management policy through `hdev->dram_default_page_mapping` and `prop->dram_supports_virtual_memory`.
- Diagnostic output from `hl_mmu_v1_get_tlb_info` feeds the common `hl_mmu_va_to_pa` and related debug paths.

## Risks
- DRAM mapping logic assumes huge pages only; attempting to unmap a non-huge DRAM mapping is treated as a fault.
- Default-page mode changes unmap semantics substantially. A caller expecting a truly absent mapping after unmap will instead get a remap to the shared default page.
- `hl_mmu_v1_ctx_fini` logs and force-frees leftover page tables, so upstream lifetime bugs can be masked into teardown-time warnings instead of immediate failures.
- Map rollback only frees newly allocated HOPs. If a partially initialized path acquires extra reference counts before failure, correctness depends on the ordering remaining exact.
- `swap_in`/`swap_out` are empty, so any future caller expecting paging-state transitions would get no behavior here.

## Test/Build Signals
- This file is validated indirectly through the common MMU interface binding in `hl_mmu_v1_set_funcs`.
- Runtime signals include `dev_err` for duplicate mappings, invalid DRAM unmaps, and leaked page tables during context teardown.
- The presence of explicit default-page setup/teardown paths suggests useful targeted tests: non-kernel ASID init/fini, duplicate DRAM map attempts, and unmap behavior against default-page entries.
