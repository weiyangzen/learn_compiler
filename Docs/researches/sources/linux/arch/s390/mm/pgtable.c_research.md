# Research: sources/linux/arch/s390/mm/pgtable.c

## Purpose
Provides s390 low-level page-table entry exchange and TLB invalidation helpers, including direct versus lazy flush variants, guest-aware invalidation, and THP pgtable deposit/withdraw support.

## Important APIs/Data Structures
- Attribute helper `pgprot_writecombine()`.
- PTE update APIs: `ptep_xchg_direct()`, `ptep_xchg_lazy()`, `ptep_reset_dat_prot()`, `ptep_modify_prot_start()`, `ptep_modify_prot_commit()`.
- PMD/PUD update APIs: `pmdp_xchg_direct()`, `pmdp_xchg_lazy()`, `pudp_xchg_direct()`.
- Internal flush helpers choose `IPTE`/`IDTE` local or global invalidation based on CPU attachment and guest context.
- THP helpers under `CONFIG_TRANSPARENT_HUGEPAGE`: `pgtable_trans_huge_deposit()` and `pgtable_trans_huge_withdraw()`.

## Control Flow
Update paths disable preemption, inspect the old entry, increment `mm->context.flush_count`, invalidate locally or globally depending on whether the mm is attached only to the current CPU, then write the replacement entry. Lazy variants invalidate by marking the entry invalid and setting `flush_mm` when possible, deferring a broader flush. When guest TLB support exists, the helpers derive extra invalidation options from `mm->context.gmap_asce`. THP helpers manage a FIFO list of deposited page tables hanging off a PMD.

## Dependencies
- s390 `IPTE`, `IDTE`, and `RDP` primitives plus machine facility detection.
- MM context fields `cpu_attach_mask`, `flush_count`, `flush_mm`, `asce`, and `gmap_asce`.
- Generic THP and pmd-lock conventions.

## Integration Points
- Core backend used by generic MM protection changes and page-table teardown on s390.
- Guest-aware invalidation ties this file to KVM/gmap MM context state.
- `pgprot_writecombine()` depends on MIO-related writeback bits initialized elsewhere in the architecture.

## Risks
- Lazy invalidation deliberately relies on deferred flush state; misuse can leave stale translations visible.
- `ptep_reset_dat_prot()` is only valid when the new entry differs in very limited ways, because RDP does not fully invalidate the mapping.
- Guest-ASCE option selection is subtle and must track virtualization semantics.

## Test/Build Signals
- `CONFIG_TRANSPARENT_HUGEPAGE` enables the deposited-pgtable queueing path.
- Exported symbols indicate broad use by generic MM and other s390 code.
- Correctness is mainly observed through absence of stale-TLB bugs and successful hugepage collapse/split behavior.
