# Research: sources/linux/arch/powerpc/kvm/e500_mmu.c

## Purpose
Implements guest-visible Book E e500 TLB behavior for KVM PR/e500 guests. It owns the software model of guest TLB0/TLB1 state, emulates MMU/TLB instructions, exposes TLB state through KVM register interfaces, and coordinates with host shadow-TLB code when guest mappings change.

## Important APIs/Data Structures
`struct kvmppc_vcpu_e500` is the central state holder: `gtlb_arch` stores guest TLB entries, `gtlb_params` and `gtlb_offset` describe geometry, `gtlb_priv` tracks host-shadow backing, and `g2h_tlb1_map` tracks TLB1 shadow fanout. Key entry points are `kvmppc_e500_emul_mt_mmucsr0()`, `kvmppc_e500_emul_tlbivax()`, `kvmppc_e500_emul_tlbilx()`, `kvmppc_e500_emul_tlbre()`, `kvmppc_e500_emul_tlbsx()`, `kvmppc_e500_emul_tlbwe()`, `kvmppc_core_vcpu_translate()`, `kvm_vcpu_ioctl_config_tlb()`, and `kvmppc_e500_tlb_init()/uninit()`.

## Control Flow
Address lookup starts with `kvmppc_e500_tlb_index()`, which searches TLB0 by set/way and TLB1 by linear scan guarded by cached min/max address bounds. Miss paths call `kvmppc_e500_deliver_tlb_miss()` to populate MAS registers for guest handlers. Write/invalidate emulation routes through `kvmppc_e500_gtlbe_invalidate()` plus `inval_gtlbe_on_host()`/`kvmppc_core_flush_tlb()` to tear down host shadows before mutating guest entries. `kvmppc_e500_emul_tlbwe()` updates the guest entry, refreshes TLB1 range caches, and pre-maps safe entries via `kvmppc_mmu_map()`. Initialization builds default TLB geometry, while `KVM_CAP_SW_TLB` reconfiguration replaces the backing arrays with userspace-provided shared pages.

## Dependencies
Depends directly on `e500_mmu_host.h` for host-shadow lifecycle, `trace_booke.h` for TLB write/release tracing, and `timing.h` for exit accounting macros. It also relies heavily on e500 helper macros from `e500.h` and generic KVM core facilities such as SRCU, `get_user_pages_fast()`, `vmap()`, and one-reg/sregs ioctl plumbing.

## Integration Points
This file is the guest-side half of the e500 MMU split: `e500_mmu_host.c` consumes guest entries to create host TLB shadows, and `e500mc.c` calls `kvmppc_e500_tlb_init()` during vCPU creation. Generic instruction emulation reaches these handlers through subarch hooks, while userspace can inspect or configure state through sregs, one-reg, `KVM_CAP_SW_TLB`, and `KVM_DIRTY_TLB`.

## Risks
Correctness depends on keeping guest TLB invalidation and host shadow invalidation in lockstep; stale shadows would create wrong translations or permissions. The SW-TLB reconfiguration path is sensitive to user-provided geometry, pinned pages, and partial allocation failures. TLB1 range caching is an optimization that must be recomputed exactly when edge entries move, or searches can incorrectly skip valid entries.

## Test/Build Signals
No standalone tests live in this file. Build signals are the exported/non-static entry points consumed by the e500 subarch, the tracepoints in `trace_booke.h`, and the ioctl paths in generic PowerPC KVM. The safest validation targets are guest TLB instruction behavior, one-reg/sregs round-trips, and SW-TLB reconfiguration plus dirty-TLB flush handling.
