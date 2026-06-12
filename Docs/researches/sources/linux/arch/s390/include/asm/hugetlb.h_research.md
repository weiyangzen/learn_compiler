# Research: sources/linux/arch/s390/include/asm/hugetlb.h

## Purpose
Implements s390-specific hugepage PTE operations and advertises the hugepage capabilities supported by the architecture.

## Important APIs/data structures
Key interfaces are `set_huge_pte_at()`, `__set_huge_pte_at()`, `huge_ptep_get()`, `__huge_ptep_get_and_clear()`, `huge_ptep_set_access_flags()`, and `huge_ptep_set_wrprotect()`. `hugepages_supported()` is wired to `cpu_has_edat1()`.

## Control flow
Most helpers follow a read-clear-rewrite pattern: fetch the current huge PTE, clear it with arch-specific logic, and reinstall a modified value if access flags changed. `huge_pte_clear()` selects either region-3-empty or segment-empty encoding based on the entry type.

## Dependencies
Depends on generic MM types plus `asm/page.h`, and ends by including `asm-generic/hugetlb.h`. Feature exposure is gated by CPU capability rather than by extensive config branching inside the file.

## Integration points
Consumed by the generic hugetlb and THP-adjacent MM code paths whenever s390 huge mappings are installed, cleared, write-protected, or faulted.

## Risks
Huge mappings on s390 can be encoded as region or segment entries, so type discrimination must stay exact. A wrong clear/rewrite path can leave stale translations or mis-size mappings in the hardware tables.

## Test/build signals
Signals come from hugetlb build coverage and runtime mapping/unmapping/write-protect behavior on EDAT1-capable machines. There is no direct self-test in the header; regressions would show up in hugetlb faults or TLB behavior.
