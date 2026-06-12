# Research: sources/linux/arch/arm64/kvm/mmu.c

## Purpose
This file is the arm64 KVM MMU control plane. It initializes hyp and stage-2 page tables, manages hyp address-space mappings, owns stage-2 teardown/flush/write-protect flows, validates memslots, services guest stage-2 aborts for RAM/MMIO/gmem/pKVM/nested guests, and coordinates dirty logging, huge-page splitting, and cache-maintenance policy.

## Important APIs/Data Structures
- Global MMU state: `hyp_pgtable`, `kvm_hyp_pgd_mutex`, `io_map_base`, `__hyp_va_bits`.
- Stage-2 lifecycle: `kvm_init_stage2_mmu()`, `kvm_uninit_stage2_mmu()`, `kvm_free_stage2_pgd()`, `kvm_stage2_unmap_range()`, `kvm_stage2_flush_range()`, `kvm_stage2_wp_range()`.
- Hyp mapping APIs: `create_hyp_mappings()`, `create_hyp_io_mappings()`, `create_hyp_exec_mappings()`, `create_hyp_stack()`, `hyp_alloc_private_va_range()`.
- Fault path: `kvm_handle_guest_abort()`, `kvm_handle_guest_sea()`, `user_mem_abort()`, `gmem_abort()`, `pkvm_mem_abort()`.
- Memslot hooks: `kvm_arch_prepare_memory_region()`, `kvm_arch_commit_memory_region()`, `kvm_arch_flush_shadow_memslot()`.
- Fault descriptors: `struct kvm_s2_fault_desc`, `struct kvm_s2_fault_vma_info`.
- MMU backends: `kvm_s2_mm_ops`, `kvm_hyp_mm_ops`, `kvm_user_mm_ops`.

## Control Flow
- Boot/init path:
  - `kvm_mmu_init()` allocates the hyp page table, maps the hyp idmap text, and seeds the EL2 private VA allocator.
  - `kvm_init_stage2_mmu()` computes VTCR/IPA size, allocates the stage-2 page table, and initializes auxiliary state such as `last_vcpu_ran` and eager-split caches.
- Memory maintenance path:
  - range helpers chunk large operations to avoid long lock hold times,
  - stage-2 unmap/flush/write-protect operations funnel into the generic page-table backend,
  - dirty logging can force eager huge-page splitting.
- Guest abort path:
  - `kvm_handle_guest_abort()` classifies SEA vs translation/permission/access-flag/exclusive faults,
  - resolves nested stage-2 translation first for nested guests,
  - routes out-of-slot accesses to MMIO or reinjection,
  - handles access-flag faults locally,
  - otherwise builds `kvm_s2_fault_desc` and dispatches to `pkvm_mem_abort()`, `gmem_abort()`, or `user_mem_abort()`.
- User-backed fault handling pins PFNs, derives mapping size/protections, sanitizes MTE tags when needed, and either maps a new leaf/block or relaxes permissions on an existing mapping.

## Dependencies
- Uses the generic page-table engine in `hyp/pgtable.c` through `KVM_PGT_FN(...)`, which switches to pKVM alternatives when protected mode is active.
- Depends on host MM, VMA, hugepage, cache-maintenance, and signal infrastructure.
- Uses tracepoints from `<trace/events/kvm.h>` and local tracing hooks.
- Integrates with nested virtualization helpers, pKVM hyp calls, guest-memfd helpers, and MMU notifier sequencing.

## Integration Points
- This file is the primary consumer of the page-table APIs exported by `hyp/pgtable.c`.
- `mmio.c` handles the device/I/O exit side once `kvm_handle_guest_abort()` decides the fault is not RAM-backed.
- Hyp tracing and other EL2 facilities reuse the hyp mapping/sharing helpers defined here.
- Memslot lifecycle callbacks use this file to synchronize stage-2 mappings with userspace memory-region changes.

## Risks
- Concurrency is intricate: the file mixes `mmu_lock`, SRCU, `mmap_read_lock`, `mmu_invalidate_seq`, RCU-delayed freeing, and per-vCPU fault-time caches.
- Mapping policy depends on cacheability, PFNMAP/MIXEDMAP semantics, MTE, hugepage alignment, nested stage-2 permissions, and protected-VM restrictions.
- Fault handling deliberately returns `0`, `1`, negative errno, or userspace exits depending on context; callers must preserve those semantics.
- Hyp/private mapping allocation assumes the EL2 VA layout leaves room below the idmap region; overflow is treated as fatal.

## Test/Build Signals
- The file contains many `WARN_ON`, `VM_BUG_ON`, `BUG_ON`, and explicit `kvm_err()` paths that act as runtime correctness signals.
- Tracepoints such as `trace_kvm_guest_fault`, `trace_kvm_access_fault`, `trace_kvm_set_way_flush`, and `trace_kvm_toggle_cache` provide runtime observability.
- Build-time integration is broad: this file touches hyp page tables, protected KVM, nested virtualization, dirty logging, huge pages, and MTE, so API drift surfaces quickly during compilation.
