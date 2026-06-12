# Research: sources/linux/arch/powerpc/kvm/e500_mmu_host.c

## Purpose
Implements the host-side shadow MMU for e500 guests. It translates guest TLB entries into host TLB entries, writes and invalidates hardware TLB state, manages reverse mappings between guest TLB1 entries and host TLB1 slots, and bridges guest physical mappings to host PFNs.

## Important APIs/Data Structures
The main public APIs are `inval_gtlbe_on_host()`, `kvmppc_core_flush_tlb()`, `kvmppc_mmu_map()`, `kvmppc_load_last_inst()`, `kvm_unmap_gfn_range()`, `kvm_age_gfn()`, `kvm_test_age_gfn()`, `e500_mmu_host_init()`, and `e500_mmu_host_uninit()`. `struct tlbe_priv` carries per-guest-entry host backing metadata such as PFN, writability, and whether a TLB1 mapping expanded into a bitmap of host TLB1 entries. `host_tlb_params`, `g2h_tlb1_map`, and `h2g_tlb1_rmap` define the shadow allocation model.

## Control Flow
Guest writes eventually call `kvmppc_mmu_map()`, which selects TLB0 or TLB1 shadowing. `kvmppc_e500_shadow_map()` is the core translation path: it faults in the guest frame, checks invalidation sequencing under `kvm->mmu_lock`, reads host WIMG attributes from the host PTE, optionally coalesces TLB1 mappings to larger host pages, and prepares a shadow TLBE. The resulting entry is written with `write_stlbe()` and either a TLB0 victim path or rotating TLB1 shadow slot. Invalidation paths reverse this by clearing hardware entries, reverse maps, and per-entry flags. Instruction fetch emulation under HV uses `kvmppc_load_last_inst()` to resolve the current guest PC via hardware TLB search and safely read the backing instruction from RAM.

## Dependencies
Depends on `e500.h`, `timing.h`, and `trace_booke.h`, plus PowerPC SPR/TLB primitives and generic KVM MMU helpers such as `__kvm_faultin_pfn()`, `gfn_to_memslot()`, notifier retry logic, and MMIO notifier callbacks. It is tightly coupled to guest TLB layouts defined in `e500_mmu.c`.

## Integration Points
`e500_mmu.c` calls into this file for flushes, host shadow invalidation, and pre-mapping. `e500mc.c` uses `kvmppc_e500_tlbil_all()/one()` indirectly during vCPU load and host invalidation. The generic MMU notifier entry points let the wider KVM memory subsystem force conservative full shadow flushes when guest memory backing changes.

## Risks
This file manipulates real host TLB state and host PFN references, so ordering and cleanup bugs are high impact. The fallback MMU notifier policy is intentionally blunt, which is safe but expensive. The shadow sizing logic for huge pages and TLB1 reverse maps is subtle; mistakes can create aliasing, leaked references, or permission mismatches between guest and host.

## Test/Build Signals
No local tests exist. Build signals include successful compilation under BookE/e500 configs, tracepoints for shadow writes and reference release, and the presence of MMU notifier hooks. Runtime validation should cover guest TLB0/TLB1 mappings, TLB flushes after memslot invalidation, and instruction emulation paths that rely on `kvmppc_load_last_inst()`.
