# Research: sources/linux/arch/riscv/kvm/gstage.c

## Purpose
Provides the low-level guest-stage page table manipulation layer for RISC-V KVM: page-table walking, mapping, huge-page splitting, unmapping, write-protection, and G-stage mode detection.

## Important APIs/Data Structures
- `struct kvm_gstage` and `struct kvm_gstage_mapping`: shared paging context and requested mapping description.
- Walk helpers: `gstage_pte_index()`, `kvm_riscv_gstage_get_leaf()`, level/page-size conversion helpers.
- Mutation entry points: `kvm_riscv_gstage_set_pte()`, `map_page()`, `split_huge()`, `op_pte()`, `unmap_range()`, `wp_range()`.
- `kvm_riscv_gstage_max_pgd_levels`: detected architectural maximum mode.

## Control Flow
- Mapping starts by converting page size to a page-table level, checking for existing leaf mappings, optionally splitting huge mappings, building a final PTE, and installing it through `set_pte()`.
- Unmap/write-protect operations repeatedly find the covering leaf, derive the page size, and recurse through child page tables when necessary.
- TLB invalidation is centralized in `gstage_tlb_flush()`, which chooses local or VM-wide hfence operations based on `gstage->flags`.
- Init-time mode detection probes `HGATP` for the highest supported G-stage mode, resets `HGATP`, and flushes guest translations.

## Dependencies
- Uses RISC-V page-table primitives, `kvm_mmu_memory_cache`, and hfence helpers from `tlb.c`.
- Consumed heavily by `mmu.c`.

## Integration Points
- `mmu.c` wraps these primitives for demand-fault handling, memslot invalidation, and IO remapping.
- `main.c` relies on `kvm_riscv_gstage_mode_detect()` during module initialization.

## Risks
- Huge-page split and write-protect interactions are subtle, especially around dirty logging and later reaggregation.
- The code intentionally does not rebuild huge mappings in some cases, trading simplicity for possible long-lived fragmentation.
- Any level/order miscalculation corrupts the guest address space directly.

## Test/Build Signals
- Build-time validation is mostly type/symbol linkage.
- Runtime signals include correct guest page-fault recovery, memslot invalidation, and TLB flush behavior across CPUs and VMIDs.
