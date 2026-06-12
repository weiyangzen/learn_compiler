# Research: sources/linux/arch/powerpc/kvm/book3s_64_mmu_host.c

## Purpose
This file implements the host-shadow side of 64-bit Book3S PR hash MMU support. It translates guest PTE results into host HPTE inserts, maintains host VSID mappings and shadow SLB state, and initializes or tears down the host MMU context for PR guests.

## Important APIs/data structures
Key entry points are `kvmppc_mmu_map_page()`, `kvmppc_mmu_unmap_page()`, `kvmppc_mmu_map_segment()`, `kvmppc_mmu_flush_segment()`, `kvmppc_mmu_flush_segments()`, `kvmppc_mmu_init_pr()`, and `kvmppc_mmu_destroy_pr()`. Important structures include the per-vCPU `sid_map`, the prototype VSID allocation window (`proto_vsid_first/max/next`), and the shadow vCPU SLB array returned by `svcpu_get()`.

## Control flow
`kvmppc_mmu_init_pr()` allocates one host context ID and derives the VSID namespace for that vCPU. On guest faults, `kvmppc_mmu_map_page()` faults in the host PFN, resolves a host VSID for the guest segment, computes the host VPN and hash, attempts primary then secondary HPTE insertion through `mmu_hash_ops`, and records the installed mapping in the HPTE cache for later invalidation. Segment installation uses `kvmppc_mmu_next_segment()` to reuse or allocate a shadow SLB slot, then writes the host SLB encoding into the shadow vCPU save area.

## Dependencies
The file depends on hash-MMU backends in `mmu_hash_ops`, context allocation via `hash__alloc_context_id()`, page-key helpers from `<linux/pkeys.h>`, and local tracing hooks in `trace_pr.h`. It also relies on guest-side VSID synthesis from `book3s_64_mmu.c`.

## Integration points
This is the partner to the guest translation layer in `book3s_64_mmu.c` and to the assembly SLB loader in `book3s_64_slb.S`. The host mappings it installs are what the PR entry path actually runs with when guest code executes in problem state.

## Risks
Because the file bridges guest permissions to host HPTE permissions, mistakes can either overgrant access or produce spurious faults. VSID recycling flushes all shadow segments and HPTEs, so stale caches or incorrect collision handling can cause aliasing. The use of `mmu_invalidate_seq` also means concurrency with mmu notifiers matters.

## Test/build signals
This file is built into PR-capable 64-bit Book3S configurations. Useful runtime signals are correct page-fault-driven HPTE insertion, accurate 64K-page handling, SLB slot reuse and invalidation, and trace events indicating expected segment mappings and HPTE placements.
