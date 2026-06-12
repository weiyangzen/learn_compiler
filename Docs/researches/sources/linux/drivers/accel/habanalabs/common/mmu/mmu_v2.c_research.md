# Research: sources/linux/drivers/accel/habanalabs/common/mmu/mmu_v2.c

## Purpose
This file implements the version-2 device-resident MMU backend used by Gaudi2-class ASICs for DRAM/HMMU mappings. Compared with v1, it uses a six-hop-capable layout and always treats this backend as DRAM-only.

## Important APIs and Data Structures
- `hl_mmu_v2_set_funcs`: binds the v2 DR backend into `struct hl_mmu_funcs`.
- `hl_mmu_v2_ctx_init`, `hl_mmu_v2_ctx_fini`: initialize and drain `ctx->mmu_shadow_hash`.
- `hl_mmu_v2_map`, `hl_mmu_v2_unmap`: DRAM mapping primitives for the v2 hierarchy.
- `hl_mmu_v2_get_tlb_info`: page-table walk helper used by common translation/debug code.
- Uses the common DR helpers from `mmu.c` and `struct hl_mmu_properties` from `asic_prop.dmmu`.

## Control Flow
- Context init only initializes the per-context shadow hash. Teardown warns if the hash is not empty, then force-frees every remaining `pgt_info`.
- `hl_mmu_v2_map` rejects non-DRAM mappings immediately. It scrambles both VA and PA through ASIC hooks, then starts from preallocated HOP0 and walks/allocates up to the last hop defined by `dmmu.num_hops - 1`.
- For each intermediate hop it computes the PTE slot with `hl_mmu_get_hop_pte_phys_addr`, allocates missing HOPs through `hl_mmu_dr_get_alloc_next_hop_addr`, and reads the current shadow PTE value.
- If the terminal PTE is already present, the function logs the existing hop contents and returns `-EINVAL`.
- On success it writes the scrambled final PA with `last_mask | PAGE_PRESENT_MASK`, backfills newly allocated intermediate PTEs, and increments PTE reference counts on populated HOPs.
- On failure it frees only the newly created HOPs.
- `hl_mmu_v2_unmap` is the reverse path: it scrambles the VA, walks the HOP chain, detects whether a huge mapping terminated before the nominal last hop, clears the terminal PTE, then frees empty HOPs upward until a parent still has references.
- `hl_mmu_v2_get_tlb_info` walks physical page tables through `asic_funcs->read_pte`, reports the used hops, and descrambles the terminal PA when scrambling was applied.
- `swap_in` and `swap_out` remain stubs here as well.

## Dependencies
- Includes `mmu_general.h` and `mmu_v2_0.h` in addition to the common driver header.
- Uses DR helper functions and common hop helpers from `mmu.c`.
- Depends on ASIC hooks for address scrambling, descrambling, and hardware PTE reads.
- Uses kernel hash helpers and logging macros.

## Integration Points
- Selected by `hl_mmu_if_set_funcs` for `ASIC_GAUDI2`, `ASIC_GAUDI2B`, `ASIC_GAUDI2C`, and `ASIC_GAUDI2D`.
- Only covers device-resident DRAM mappings; host-resident PMMU mappings for the same ASIC family are handled by `mmu_v2_hr.c`.
- Feeds the common MMU translation path via `get_tlb_info`.

## Risks
- The backend hard-rejects non-DRAM calls. Any caller misclassifying a PMMU address before dispatch gets `-EINVAL`.
- DRAM unmap still assumes huge-page semantics and faults if the resolved mapping is not huge.
- Teardown force-frees leaked HOPs, which is useful for cleanup but also indicates upstream context-lifetime bugs.
- Scrambling is central to correctness. Any mismatch between map, unmap, and TLB-walk scrambling rules will corrupt translation without this file being able to detect the root cause.

## Test/Build Signals
- Binding is explicit in `hl_mmu_v2_set_funcs`, so successful compilation plus correct ASIC dispatch is the basic build signal.
- Negative runtime signals are clear: duplicate mappings, unmapped VA walks, invalid hop addresses, and leftover `pgt_info` entries during context teardown.
- Useful runtime validation would focus on scrambled DRAM map/unmap pairs, huge-page early termination in TLB walks, and allocation-failure rollback.
