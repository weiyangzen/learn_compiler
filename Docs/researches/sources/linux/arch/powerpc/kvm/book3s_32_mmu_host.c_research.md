# Research: sources/linux/arch/powerpc/kvm/book3s_32_mmu_host.c

## Purpose
This file implements the host-shadow side of 32-bit Book3S PR MMU emulation. It maps guest-translated pages into the host hash table, tracks guest-to-host VSID mappings, maintains shadow segment-register state, and tears those mappings down when invalidated.

## Important APIs/data structures
Primary entry points are `kvmppc_mmu_map_page()`, `kvmppc_mmu_unmap_page()`, `kvmppc_mmu_map_segment()`, `kvmppc_mmu_flush_segments()`, `kvmppc_mmu_init_pr()`, and `kvmppc_mmu_destroy_pr()`. Important state includes the global host hash-table base `htab`, `htabmask`, and per-vCPU `sid_map`, `vsid_pool`, and context IDs in `struct kvmppc_vcpu_book3s`.

## Control flow
`kvmppc_mmu_init_pr()` allocates host context IDs, derives the VSID pool, reads `SDR1`, and initializes the HPTE cache. On a guest page fault, `kvmppc_mmu_map_page()` faults in the host PFN, resolves or creates a host VSID for the guest segment, searches a primary then secondary PTEG slot, optionally evicts, writes a host HPTE under interrupt disable, and records the mapping in the shadow HPTE cache. Segment installation flows through `kvmppc_mmu_map_segment()`, which converts guest ESIDs to host SR values stored in the shadow vCPU area.

## Dependencies
The file depends on host hash-MMU internals such as `__init_new_context()`, `CTX_TO_VSID()`, `__destroy_context()`, and TLB instructions like `tlbie`. It consumes guest translation results from the guest MMU layer and shared Book3S helpers from `book3s.h`.

## Integration points
This file is paired directly with `book3s_32_mmu.c`: guest translation produces `struct kvmppc_pte`, then this file materializes it into host MMU state. The shadow segment-register array it updates is consumed by the low-level entry/exit assembly in `book3s_32_sr.S`.

## Risks
The host hash-table manipulation is low-level and assumes 32-bit page size and non-SMP constraints, as shown by the compile-time `#error` guards. VSID reuse flushes all segment state and HPTEs, so bugs in map allocation or invalidation can cause aliasing or stale translations across guests or vCPUs.

## Test/build signals
This file only builds in the 32-bit Book3S PR configuration and explicitly rejects unsupported page-size or SMP combinations. Runtime signals are successful fault-driven mapping, correct segment shadow updates, and clean teardown with no stale translations after guest TLB invalidations or vCPU destruction.
