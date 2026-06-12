# Research: sources/linux/arch/mips/kvm/mmu.c

## Purpose
This file implements the KVM/MIPS guest-physical-address MMU layer. It owns the GPA-to-host-page page tables, dirty/accessed page state transitions, GPA fault handling, and timer migration helpers that run when a VCPU moves between host CPUs.

## Important APIs/Data Structures
- `kvm_pgd_alloc()` and `kvm_pgd_init()` allocate and initialize the root GPA page directory.
- `kvm_mips_walk_pgd()` and `kvm_mips_pte_for_gpa()` walk or allocate GPA page-table levels.
- Flush and state-transition routines include `kvm_mips_flush_gpa_pt()`, `kvm_mips_mkclean_gpa_pt()`, `kvm_arch_mmu_enable_log_dirty_pt_masked()`, `kvm_age_gfn()`, and `kvm_test_age_gfn()`.
- Fault handling is split between `_kvm_mips_map_page_fast()` for already-mapped pages and `kvm_mips_map_page()` for the slow path that consults KVM core.
- `kvm_mips_handle_vz_root_tlb_fault()` bridges GPA mapping to root-TLB invalidation.
- `kvm_arch_vcpu_load()` and `kvm_arch_vcpu_put()` coordinate callback-driven VCPU state load/save and CPU migration bookkeeping.

## Control Flow
- GPA page tables start fully populated with pointers to invalid tables, mirroring Linux page-table shape but for guest physical space.
- Flush operations recursively descend PGD/PUD/PMD/PTE levels, clear present mappings in the target GFN range, and free lower levels only when the full subrange became empty.
- Dirty/accessed transitions are generated through the `BUILD_PTE_RANGE_OP` macro family, which walks a GFN range and rewrites PTE bits using operations like `pte_mkclean()` and `pte_mkold()`.
- The fast GPA-fault path checks for an existing mapping under `mmu_lock`, upgrades old pages to young, optionally upgrades clean writable pages to dirty, and returns existing PTEs without involving generic KVM fault resolution.
- The slow path first tops up a per-VCPU page-table allocation cache, snapshots `mmu_invalidate_seq`, asks generic KVM for a PFN with `kvm_faultin_pfn()`, retries on concurrent invalidation, allocates page-table levels as needed, installs a new PTE, and marks the guest page dirty when necessary.
- When a root TLB fault is resolved successfully, `kvm_mips_handle_vz_root_tlb_fault()` forces invalidation of the stale root TLB entry so derived mappings are rebuilt from the fresh GPA table.
- VCPU load/put paths migrate the Count hrtimer when the VCPU moves CPUs, then delegate hardware state load/save to the callback table.

## Dependencies
- Depends on generic KVM MMU utilities such as `kvm_mmu_memory_cache`, `kvm_faultin_pfn()`, `mark_page_dirty()`, and notifier sequencing with `mmu_invalidate_seq`.
- Uses Linux page-table primitives from `asm/pgalloc.h` and `asm/mmu_context.h`.
- Integrates with `tlb.c` through `kvm_vz_host_tlb_inv()` for derived root-TLB invalidation.
- Uses callback hooks `vcpu_load()` and `vcpu_put()` supplied by the MIPS backend.

## Integration Points
- VM memory-region updates in `mips.c` call into the flush and dirty-protect helpers here.
- Exit handlers and TLB-miss handlers rely on this file to turn guest physical faults into valid GPA mappings.
- The VCPU migration path ties Count/Compare behavior from `emulate.c` to scheduler movement.

## Risks
- The slow path is sensitive to concurrent MMU invalidation and relies on the correct memory-ordering relationship around `mmu_invalidate_seq`.
- GPA page-table correctness is foundational; stale mappings can leak wrong host pages into the guest or break dirty/accessed accounting.
- The fast path silently upgrades page state bits, which is efficient but can hide ordering bugs if callers assume more explicit synchronization.
- The flush code frees lower-level tables based on range coverage, so index and bound calculations must stay exact across folded and unfolded page-table configurations.

## Test/Build Signals
- Dirty logging, idle-page aging, and MMIO-versus-memory fault resolution all exercise this file.
- Successful guest memory access after a previously unmapped GPA fault is the main functional signal.
- Build-time behavior changes with `__PAGETABLE_PMD_FOLDED`, which selects different cache-depth expectations and traversal shapes.
