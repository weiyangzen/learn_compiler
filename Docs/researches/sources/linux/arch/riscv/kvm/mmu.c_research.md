# Research: sources/linux/arch/riscv/kvm/mmu.c

## Purpose
Implements the higher-level RISC-V KVM MMU layer on top of G-stage primitives: memslot validation, demand mapping, IO remapping, dirty-log write protection, aging, and PGD lifecycle.

## Important APIs/Data Structures
- IO map helpers: `kvm_riscv_mmu_ioremap()` / `iounmap()`.
- Fault path: `kvm_riscv_mmu_map()`.
- Memslot hooks: `kvm_arch_prepare_memory_region()`, `commit_memory_region()`, `flush_shadow_memslot()`, `flush_shadow_all()`.
- Aging helpers: `kvm_unmap_gfn_range()`, `kvm_age_gfn()`, `kvm_test_age_gfn()`.
- PGD management: `kvm_riscv_mmu_alloc_pgd()`, `free_pgd()`, `update_hgatp()`.

## Control Flow
- Memory-region preparation validates GPA bounds, VMA permissions, and PFNMAP/dirty-log incompatibility.
- Demand faults in `kvm_riscv_mmu_map()` top up page-table cache, inspect VMA page size, fault in the host PFN, optionally promote to huge mappings, and call `kvm_riscv_gstage_map_page()`.
- Dirty logging write-protects ranges either per memslot or per mask span.
- PGD teardown unmaps the entire guest GPA space before freeing the root page table page.

## Dependencies
- Built on `gstage.c` and `tlb.c` interfaces plus core KVM mmu helpers like `__kvm_faultin_pfn()`.
- AIA IMSIC migration uses the IO remap helpers to redirect guest IMSIC pages.

## Integration Points
- `vcpu_exit.c` calls `kvm_riscv_mmu_map()` to resolve guest page faults.
- VCPU load uses `kvm_riscv_mmu_update_hgatp()` to program `HGATP`.
- Memslot and dirty-log operations from generic KVM flow into these hooks.

## Risks
- Fault handling must coordinate `mmu_invalidate_seq`, page pinning, and `mmu_lock`; mistakes create stale mappings or use-after-free risk.
- Hugepage promotion rules are conservative but complex, especially around alignment and THP detection.
- Some hooks are empty stubs, so future features may assume behavior that is not present yet.

## Test/Build Signals
- Errors emit explicit `kvm_err()` messages for VMA lookup, invalid page size, cache top-up, and mapping failures.
- Runtime validation depends on guest memory faults, dirty logging, aging, and MMIO-backed IMSIC remapping all behaving correctly.
