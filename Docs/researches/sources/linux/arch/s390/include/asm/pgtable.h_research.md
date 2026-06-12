# Research: sources/linux/arch/s390/include/asm/pgtable.h

## Purpose
Defines the full s390 page-table model: entry-bit encodings, hierarchy geometry, protection maps, swap encoding, TLB invalidation helpers, huge/THP behavior, and the bulk of inline MMU manipulation logic.

## Important APIs/data structures
This header exports a very large API surface including page/segment/region bit definitions, `PAGE_*` and `SEGMENT_*` protections, hierarchy geometry macros, entry predicates like `pte_present()`/`pmd_leaf()`, modifiers like `pte_modify()`/`pmd_modify()`, invalidation helpers such as `__ptep_ipte()` and `__pmdp_idte()`, page-table walk helpers `pgd_offset()`/`pmd_offset()`, swap encoders `__swp_entry()`/`mk_swap_pte()`, and vmem mapping hooks.

## Control flow
The control flow encoded here is the MMU lifecycle itself: create and inspect multi-level entries, atomically update them, decide whether hardware can use RDP optimization versus full invalidation, flush TLBs with IPTE/IDTE/CRDTE primitives, and translate between software MM concepts and s390 hardware entry formats. THP/hugetlb and swap paths add specialized branches on large-entry encodings and software-only bits.

## Dependencies
Depends on generic MM/core headers, page-table checking, CPUMASK/atomic support, control-register definitions, `asm/page.h`, and UV/protected-guest support. Many later arch MM headers are thin wrappers over this file.

## Integration points
This is the central integration point for s390 memory management: generic page-fault code, TLB flushing, hugetlb/THP, swap, vmemmap setup, KASAN/KMSAN layout, KVM protected-memory checks, and module/vmalloc address-space organization all depend on it.

## Risks
This is among the highest-risk headers in the subset. It encodes hardware ABI, software MM semantics, and performance-critical invalidation decisions in one place. Small mistakes in bit masks, folded-level assumptions, or TLB invalidation rules can produce silent corruption, stale translations, or architecture-specific data-loss bugs.

## Test/build signals
Signals are broad MM stability: boot, fork/exec, mmap/munmap, swap, THP, hugetlb, vmalloc/module allocation, and KVM/protected-guest interactions. Given the size of the inline surface, configuration-matrix coverage is important.
