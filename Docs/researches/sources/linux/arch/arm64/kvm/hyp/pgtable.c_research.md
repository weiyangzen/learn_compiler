# Research: sources/linux/arch/arm64/kvm/hyp/pgtable.c

## Purpose
This file implements the generic ARM64 KVM page-table engine used by two different consumers: EL2/hyp stage-1 mappings and guest stage-2 mappings. It owns page-table walking, leaf/table creation, break-before-make sequencing, TLB maintenance, cache maintenance hooks, and stage-2 helper operations such as permission relaxation, aging, splitting, and destruction.

## Important APIs/Data Structures
- `struct kvm_pgtable_walk_data`: in-flight walk cursor with `[start, addr, end)` and the active walker.
- `struct kvm_pgtable_walker`: callback contract consumed by `kvm_pgtable_walk()`.
- `struct kvm_pgtable_mm_ops`: allocator/refcount/cache-maintenance hooks used throughout the file.
- Hyp APIs: `kvm_pgtable_hyp_init()`, `kvm_pgtable_hyp_map()`, `kvm_pgtable_hyp_unmap()`, `kvm_pgtable_hyp_destroy()`, `kvm_pgtable_hyp_pte_prot()`.
- Stage-2 APIs: `kvm_get_vtcr()`, `kvm_pgtable_stage2_map()`, `kvm_pgtable_stage2_unmap()`, `kvm_pgtable_stage2_wrprotect()`, `kvm_pgtable_stage2_relax_perms()`, `kvm_pgtable_stage2_flush()`, `kvm_pgtable_stage2_split()`, `kvm_pgtable_stage2_destroy()`, `kvm_pgtable_stage2_create_unlinked()`.
- Internal state carriers: `struct stage2_map_data`, `struct stage2_attr_data`, `struct stage2_age_data`.

## Control Flow
- Walking starts in `kvm_pgtable_walk()`, which normalizes the range and calls `_kvm_pgtable_walk()`.
- `_kvm_pgtable_walk()` iterates PGD pages, while `__kvm_pgtable_walk()` descends one table level at a time.
- `__kvm_pgtable_visit()` performs the preorder/postorder/leaf callback sequencing, reloads a PTE if a callback may have replaced it, and advances the cursor.
- Hyp mapping uses `hyp_map_walker()` to either install a leaf immediately or allocate a child table and continue descending.
- Stage-2 mapping uses `stage2_map_walker()` with two modes:
  - `TABLE_PRE` tries to collapse an existing child table into a larger block mapping.
  - `LEAF` either installs a leaf or replaces a block with a child table for finer mappings.
- Stage-2 updates use `stage2_try_break_pte()` to enforce break-before-make, perform TLB invalidation, and maintain table refcounts before `stage2_make_pte()` publishes the replacement.
- Unmap, wrprotect, mkyoung, age-test/clear, flush, split, and destroy are all implemented as specialized walkers over the same traversal core.

## Dependencies
- Type/layout helpers come from `<asm/kvm_pgtable.h>` and `<asm/stage2_pgtable.h>`.
- TLB invalidation is delegated to hyp helpers such as `__kvm_tlb_flush_vmid_ipa`, `__kvm_tlb_flush_vmid_range`, and `__kvm_tlb_flush_vmid_ipa_nsh`.
- Cache maintenance depends on optional `mm_ops->dcache_clean_inval_poc()` and `mm_ops->icache_inval_pou()` hooks.
- Feature tests gate behavior for HVHE, LPA2, XNX, stage-2 FWB, TLB range support, and hardware AF management.

## Integration Points
- `mmu.c` is the main caller for stage-2 lifecycle and fault-time mapping operations.
- Hypervisor mapping setup in `mmu.c` uses the hyp-stage APIs to build EL2 private mappings.
- TLB routines in `hyp/vhe/tlb.c` are the low-level backend used by several stage-2 walkers.
- Any caller providing `mm_ops` controls allocation, table ownership, and physical/virtual translation policy.

## Risks
- Correctness depends on exact break-before-make ordering, TLB invalidation scope, and cache maintenance placement.
- Shared walkers rely on compare-exchange and treat `-EAGAIN` as a race signal; callers must interpret it correctly.
- Table/page refcount accounting is subtle because invalid stage-2 annotations can still be “counted”.
- Large mapping optimizations are feature- and alignment-sensitive; the wrong leaf size would corrupt the address space.

## Test/Build Signals
- The file is heavily instrumented with `WARN_ON`, `WARN_ON_ONCE`, `BUG`, and feature-gated code paths, which act as internal correctness signals.
- The exported API surface is broad and is consumed by both EL2 mapping setup and the guest fault path, so compile failures here would fan out quickly.
- Barrier usage (`dsb`, `isb`, `smp_store_release`) is part of the intended contract, not incidental implementation detail.
