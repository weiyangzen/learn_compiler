# Research: sources/linux/arch/x86/kvm/mmu/mmu.c

## Purpose
Primary implementation file for x86 KVM MMU behavior. It owns shadow-page and TDP MMU page-table manipulation, reverse-mapping bookkeeping, page-fault handling, root allocation/freeing, MMIO SPTE handling, huge-page policy, NX huge-page recovery, and VM/vCPU MMU initialization and teardown.

## Important APIs/Data Structures
- `struct pte_list_desc`: compact list node used by reverse mappings to track multiple SPTE pointers for a single GFN without paying full linked-list overhead per entry.
- `struct kvm_shadow_walk_iterator`: state for walking shadow page tables level by level, with macros such as `for_each_shadow_entry()` and `for_each_shadow_entry_lockless()`.
- `struct kvm_mmu_role_regs`: CR0/CR4/EFER snapshot used to derive stable MMU roles instead of reading raw vCPU state ad hoc.
- SPTE helpers: `mmu_spte_set()`, `mmu_spte_update()`, `mmu_spte_clear_track_bits()`, `mmu_spte_get_lockless()`, `mark_mmio_spte()`, `check_mmio_spte()`.
- Rmap and slot walkers: `pte_list_add()`, `pte_list_remove()`, `rmap_add()`, `rmap_remove()`, `walk_slot_rmaps()`, `kvm_unmap_gfn_range()`, `kvm_age_gfn()`, `kvm_mmu_slot_gfn_write_protect()`.
- Shadow-page lifecycle helpers: `kvm_mmu_get_shadow_page()`, `link_shadow_page()`, `kvm_mmu_prepare_zap_page()`, `kvm_mmu_commit_zap_page()`, `kvm_mmu_zap_oldest_mmu_pages()`.
- Fault path entry points: `kvm_handle_page_fault()`, `kvm_mmu_page_fault()`, `direct_page_fault()`, `kvm_tdp_page_fault()`, `fast_page_fault()`, `direct_map()`.
- MMU context/root management: `kvm_init_mmu()`, `init_kvm_tdp_mmu()`, `kvm_init_shadow_mmu()`, `mmu_alloc_direct_roots()`, `mmu_alloc_shadow_roots()`, `kvm_mmu_free_roots()`.

## Control Flow
Module startup begins in `kvm_mmu_x86_module_init()` and `kvm_mmu_vendor_module_init()`, which snapshot NX huge-page policy, reset MMU masks, and create slab caches for shadow-page metadata. Per-VM setup flows through `kvm_mmu_init_vm()` and optional NX huge-page recovery thread startup in `kvm_mmu_post_init_vm()`.

Per-vCPU MMU mode selection happens in `kvm_init_mmu()`. It converts CR0/CR4/EFER plus guest-mode/SMM state into a `kvm_cpu_role`, then chooses one of three contexts: nested MMU, TDP MMU, or classic shadow MMU. Context init wires the function pointers for page-fault handling, guest page-table walking, SPTE synchronization, and reserved-bit validation.

The hot runtime path is page-fault handling. `kvm_handle_page_fault()` normalizes the architectural fault metadata, then calls `kvm_mmu_page_fault()`, which builds a `struct kvm_page_fault` via `kvm_mmu_do_page_fault()`. Direct and TDP modes both attempt `fast_page_fault()` first, a lockless fixup path that only repairs access-tracking or writable-bit issues when the leaf SPTE and permissions are still stable. If fast repair is impossible, the code tops up per-vCPU caches, faults in the host PFN, takes `mmu_lock`, rejects stale faults, and installs or updates the mapping through `direct_map()` or `kvm_tdp_mmu_map()`.

Shadow mappings are organized around `struct kvm_mmu_page` pages, linked from parent SPTEs and indexed by hash tables and rmaps. Allocation paths (`kvm_mmu_get_shadow_page()`, `kvm_mmu_alloc_shadow_page()`) reuse compatible pages when roles and GFNs match. Teardown paths (`kvm_mmu_prepare_zap_page()`, `kvm_mmu_commit_zap_page()`, `kvm_zap_obsolete_pages()`, `kvm_mmu_zap_all()`) unlink parents/children, clear leaf SPTEs, flush remote TLBs when needed, and free or RCU-retire backing pages.

Background maintenance covers policy-driven behavior. Huge-page sizing is chosen by `kvm_mmu_hugepage_adjust()` and related helpers. The NX huge-page mitigation tracks shadow pages that block executable huge mappings, then `kvm_recover_nx_huge_pages()` and its worker thread periodically zap eligible small-page shadows so huge mappings can reappear later.

## Dependencies
- Local MMU headers and helpers: `mmu.h`, `mmu_internal.h`, `tdp_mmu.h`, `spte.h`, `mmutrace.h`.
- Broader KVM/x86 support: `x86.h`, `irq.h`, `ioapic.h`, `smm.h`, `kvm_emulate.h`, `page_track.h`, `cpuid.h`, `kvm_cache_regs.h`.
- Core kernel services: slab caches, SRCU/RCU, spin/rw locks, module parameters, scheduling, signals, page and memslot abstractions.
- Vendor hooks and arch operations through `kvm_x86_ops`, EPT/NPT-specific helpers, and TDX/private-memory conditionals.

## Integration Points
- Serves as the central MMU backend used by VMX/SVM vCPU execution when guest memory accesses miss or violate permissions.
- Cooperates with memslot code for reverse mappings, dirty logging, memory attributes, MMIO generation validation, and GFN visibility checks.
- Hands private/shared memory cases to TDP and TDX-aware helpers, including `kvm_tdp_mmu_map_private_pfn()`.
- Emits extensive observability through tracepoints declared in `mmutrace.h`, including page-table walks, SPTE installs, fast faults, zap events, and huge-page splits.
- Exposes exported KVM-internal entry points such as `kvm_handle_page_fault()`, `kvm_init_mmu()`, `kvm_mmu_reset_context()`, and nested-MMU initialization helpers.

## Risks
- Concurrency is the dominant risk: this file mixes lockless SPTE reads, atomic SPTE transitions, `mmu_lock` read/write modes, RCU/SRCU protection, and remote TLB synchronization. Small ordering mistakes can create stale translations or use-after-free bugs.
- The file multiplexes several execution modes in one implementation: direct shadow paging, TDP, nested paging, EPT, NPT, and private-memory variants. A change that is correct for one path can silently regress another.
- Huge-page decisions depend on dirty logging, MMIO, NX mitigation, host mapping size, and guest paging mode. Incorrect level selection can break permissions, accounting, or performance.
- MMIO SPTE generation handling is intentionally racy around memslot updates; incorrect assumptions here can turn a stale SPTE into wrong emulation behavior.
- Root allocation/freeing and obsolete-page zapping are sensitive to refcounts and guest-visible timing. Leaks and premature frees are both plausible failure modes.

## Test/Build Signals
- Compile-time signals include struct-size `BUILD_BUG_ON()` assertions and warning macros such as `KVM_MMU_WARN_ON()` and `WARN_ON_ONCE()` guarding SPTE invariants and role assumptions.
- Runtime tracing is rich: tracepoints cover page-table walks, SPTE changes, fast page faults, MMIO SPTE validation, zap-all, and huge-page splitting.
- Functional regression signals would surface in KVM selftests, nested-virtualization tests, dirty-logging tests, private-memory/TDX flows, and stress around memslot invalidation or MMIO emulation.
- Performance-sensitive regressions are also a signal here, especially higher fault rates, increased remote TLB flushes, loss of huge mappings, or repeated fallback from fast to slow page-fault handling.
