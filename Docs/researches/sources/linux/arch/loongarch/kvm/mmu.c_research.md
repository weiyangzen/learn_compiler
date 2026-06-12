# Research: sources/linux/arch/loongarch/kvm/mmu.c

## Purpose
This file implements the LoongArch KVM stage-2 GPA-to-HPA page tables, including page-table allocation, mapping, hugepage decisions, aging/dirty tracking, shadow invalidation, and guest page-fault resolution.

## Important APIs/Data Structures
Major entry points are `kvm_pgd_alloc()`, `kvm_arch_prepare_memory_region()`, `kvm_arch_commit_memory_region()`, `kvm_arch_flush_shadow_all()`, `kvm_arch_flush_shadow_memslot()`, `kvm_unmap_gfn_range()`, `kvm_age_gfn()`, `kvm_test_age_gfn()`, `kvm_handle_mm_fault()`, and `kvm_arch_flush_remote_tlbs_memslot()`. Core internal structures include `kvm_ptw_ctx`, `kvm_pte_t`, `struct kvm_memory_slot`, and the per-vCPU `mmu_page_cache`.

## Control Flow
The fault path is `kvm_handle_mm_fault()` -> `kvm_map_page()`. That first tries `kvm_map_page_fast()` to update young/dirty bits on an existing mapping, then falls back to GUP-backed `kvm_faultin_pfn()` plus page-table creation under `mmu_lock`. Hugepage use is decided by memslot alignment, dirty-logging state, and host mapping level; huge mappings can later be split by `kvm_split_huge()` on writes. Separate page-table walkers implement flush, age, and make-clean operations over GPA ranges.

## Dependencies
This code depends on generic KVM MMU notifier protocols, LoongArch page-table layout helpers from `<asm/kvm_mmu.h>`, host-page pinning helpers, TLB-flush requests consumed by `vcpu.c`, and memslot metadata. It also assumes userspace memory changes are synchronized through KVM’s invalidate sequence.

## Integration Points
`exit.c` treats `-EFAULT` from this layer as MMIO, `vcpu.c` consumes `KVM_REQ_TLB_FLUSH` and `KVM_REQ_TLB_FLUSH_GPA`, and `vm.c` seeds root-level geometry used by `kvm_ptw_prepare()`. Dirty logging and aging integrate with generic KVM APIs via the arch hooks implemented here.

## Risks
This is one of the most sensitive files in the backend. Races with MMU notifier invalidations, hugepage splitting, or stale TLB entries can produce guest memory corruption. The distinction between absent memory and MMIO is also encoded here, so wrong return values change exit behavior at the virtualization boundary.

## Test/Build Signals
The VM stats `pages` and `hugepages` are direct signals maintained by this file. Validation includes correct guest fault recovery, memslot alignment behavior, dirty-log write protection, and remote TLB flush behavior under memory slot updates or migration.
