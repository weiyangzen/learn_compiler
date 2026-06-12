# Research: sources/linux/drivers/accel/habanalabs/common/mmu/mmu_v2_hr.c

## Purpose
This file implements the host-resident MMU backend for Gaudi2-class devices. It manages coherent DMA-backed page tables stored in host memory, tracks them by physical address, and supports both host and DRAM mappings when the MMU configuration marks the relevant range as host-resident.

## Important APIs and Data Structures
- `hl_mmu_v2_hr_set_funcs`: installs the host-resident vtable and HR helper callbacks.
- `hl_mmu_v2_hr_init`, `hl_mmu_v2_hr_fini`: thin wrappers around generic HR pool setup/teardown.
- `hl_mmu_v2_hr_ctx_init`, `hl_mmu_v2_hr_ctx_fini`: initialize and drain `ctx->hr_mmu_phys_hash`.
- `_hl_mmu_v2_hr_map`, `_hl_mmu_v2_hr_unmap`: core map/unmap routines.
- `hl_mmu_v2_hr_get_tlb_info` and `hl_mmu_v2_hr_get_tlb_mapping_params`: feed the generic HR TLB walker.
- `hl_mmu_v2_hr_get_pgt_info`, `hl_mmu_v2_hr_add_pgt_info`, `hl_mmu_v2_hr_get_hop0_pgt_info`: backend-specific implementations for the generic HR helper interface.
- `ctx->hr_mmu_phys_hash` and `hdev->mmu_priv.hr.mmu_asid_hop0`: central structures for locating HOP metadata.

## Control Flow
- Device init/fini delegate to `hl_mmu_hr_init` and `hl_mmu_hr_fini`, using PMMU hop size and full MMU page-table pool size from `asic_prop`.
- Context init just hashes `ctx->hr_mmu_phys_hash`; teardown warns on leaked HOPs and force-frees them from the HR genpool.
- `_hl_mmu_v2_hr_map` first chooses the relevant MMU properties: DRAM, normal PMMU, or huge PMMU. It then computes the last hop with `hl_mmu_v2_get_last_hop`, scrambles VA and PA, and walks from HOP0 to the terminal hop.
- For each missing intermediate hop it allocates a new DMA-backed table through `hl_mmu_hr_get_alloc_next_hop`. It computes each PTE slot in physical space, then converts it back to CPU virtual space with `hl_mmu_hr_pte_phys_to_virt` to read or write the PTE contents.
- It rejects overwriting present mappings, writes the final PTE, backfills newly created intermediate PTEs, and increments HOP reference counts.
- `_hl_mmu_v2_hr_unmap` performs the reverse walk, detects huge-page early termination, clears the terminal PTE, and releases empty HOPs upward through `hl_mmu_hr_put_pte`.
- `hl_mmu_v2_hr_get_tlb_mapping_params` classifies the VA and annotates `hops->range_type`, which lets the generic `hl_mmu_hr_get_tlb_info` reconstruct offsets correctly for DRAM, host, and host-huge ranges.
- `swap_in` and `swap_out` are placeholders with no behavior.

## Dependencies
- Includes the common driver header and `mmu_general.h`.
- Heavily depends on shared HR helpers from `mmu.c`: pool allocation, PTE physical-to-virtual translation, generic HR TLB walking, and HOP refcount maintenance.
- Uses Linux kernel hash tables and slab allocation.
- Relies on ASIC hooks for scrambling/descrambling and on `asic_prop` for hop geometry and range boundaries.

## Integration Points
- Registered by `hl_mmu_if_set_funcs` only when `prop->pmmu.host_resident` is true on Gaudi2-family devices.
- Works alongside `mmu_v2.c`; the common layer selects between DR and HR backends per mapping range and residency flag.
- Supplies backend-specific callbacks in `mmu->hr_funcs`, which the generic HR code in `mmu.c` uses for allocation lookup and TLB inspection.

## Risks
- Correctness depends on keeping the physical-address hash (`hr_mmu_phys_hash`) synchronized with every allocated and freed HOP. A missing `hash_add` or premature `hash_del` would break later lookups.
- `hl_mmu_v2_get_last_hop` derives huge-page termination from hop shifts and requested page size; if hardware semantics change, the chosen last hop could be wrong without a compile-time failure.
- As with other backends, `swap_in` and `swap_out` are no-ops.
- Teardown force-frees leaked page tables, which avoids pool leaks but can hide earlier reference-counting mistakes until shutdown.

## Test/Build Signals
- Successful kernel build requires that the HR helper callbacks referenced in `hl_mmu_v2_hr_set_funcs` stay aligned with the common `struct hl_hr_mmu_funcs` contract.
- Runtime signals include duplicate-map errors, unmapped-VA errors, invalid last-hop errors, and context teardown warnings for leaked HOPs.
- Good targeted validation would include host PMMU mappings, huge-host mappings, DRAM mappings through the HR backend, and allocation exhaustion in the HR genpool.
