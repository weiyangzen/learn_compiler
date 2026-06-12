# Research: sources/linux/mm/debug_vm_pgtable.c

## Purpose

`debug_vm_pgtable.c` is a late-boot self-test for architecture page-table helper semantics. It constructs a temporary `mm_struct`, VMA, page-table hierarchy, representative physical PFNs, swap entries, migration entries, and optional huge-page backing pages, then validates that generic helper expectations hold for PTE, PMD, PUD, P4D, PGD, HugeTLB, THP, soft-dirty, swap, migration, and huge-vmap cases.

The file is not a runtime allocator or fault handler. Its purpose is to catch architecture helper regressions through `WARN_ON()` checks after the MM subsystem is initialized enough to allocate page tables and pages.

## Important APIs/Data Structures

- `struct pgtable_debug_args` is the central test context. It stores the test `mm`, `vma`, pointers into each page-table level, saved allocated table roots for cleanup, a randomized test virtual address, normal and `PROT_NONE` protections, allocated PFNs, fixed aligned PFNs from real memory ranges, and synthetic swap/migration entries.
- `pte_basic_tests()`, `pmd_basic_tests()`, and `pud_basic_tests()` validate bit-transform helpers such as dirty, young, write, clean, old, and bad-entry predicates across all VM protection flag combinations.
- `pte_advanced_tests()`, `pmd_advanced_tests()`, and `pud_advanced_tests()` exercise setter/clearer and access-flag APIs against actual page-table slots under the required locks.
- `*_clear_tests()` and `*_populate_tests()` check non-leaf clearing and population helpers for PTE through PGD levels, with folded-level stubs compiled out where appropriate.
- `pte_special_tests()`, `*_protnone_tests()`, `*_soft_dirty_tests()`, `pte_swap_exclusive_tests()`, `pte_swap_tests()`, `pmd_softleaf_tests()`, and `swap_migration_tests()` validate specialized entry encodings.
- `pmd_thp_tests()`, `pud_thp_tests()`, `hugetlb_basic_tests()`, `pmd_huge_tests()`, and `pud_huge_tests()` cover THP, HugeTLB, and huge-vmap helper behavior.
- `init_args()` and `destroy_args()` own the lifecycle of temporary MM/VMA/page-table/page resources.

## Control Flow

The `late_initcall(debug_vm_pgtable)` entry point initializes `pgtable_debug_args`, then iterates from `VM_NONE` through `VM_SHARED | VM_EXEC | VM_WRITE | VM_READ` and runs the basic PTE/PMD/PUD transform tests for each protection value. It then runs one-off PGD/P4D and feature-specific tests for leaf detection, special entries, protnone, soft-dirty, swap, migration, THP, and HugeTLB.

Tests that modify live page-table slots are grouped under the appropriate locks: PTE tests use `pte_offset_map_lock()`, PMD tests use `pmd_lock()`, PUD tests use `pud_lock()`, and upper-level population/clear tests use `mm->page_table_lock`. The cleanup path clears populated entries, frees allocated tables and pages, releases the VMA, and drops the test `mm`.

## Dependencies

The file depends heavily on generic and architecture page-table APIs from `linux/pgtable.h`, allocation helpers from `linux/pgalloc.h`, THP/HugeTLB support, swap and migration entry helpers, memblock physical memory iteration, cache/TLB flush interfaces, and folded-level configuration macros. Many test bodies are compiled as empty stubs when architecture or kernel configuration support is absent.

## Integration Points

This file integrates with the boot initcall system through `late_initcall()`. It validates the architecture contract described by the page-table helper documentation and implicitly tests architecture implementations of the generic macros/functions. It also touches MM resource accounting through `mm_inc/dec_nr_*` counterparts indirectly via allocation/free helpers and interacts with page allocation paths for ordinary pages, PMD/PUD huge pages, and optional contiguous allocation.

## Risks

Because the test uses `WARN_ON()` rather than isolated assertions, failures become boot-time kernel warnings and can expose architecture-specific semantic drift. The test must carefully avoid touching arbitrary fixed PFNs; `init_fixed_pfns()` finds real aligned memory but treats it as an encoding target rather than dereferencing it. Resource cleanup is delicate because folded levels, huge-page allocation fallbacks, deposited PTE tables, and optional THP/PUD support all change ownership. Tests also assume correct locking discipline around page-table slot mutation; adding new tests without matching the locking pattern can create false positives or corrupt temporary page tables.

## Test/Build Signals

Build coverage is configuration-sensitive: the file compiles different paths depending on THP, HugeTLB, migration, soft-dirty, huge-vmap, NUMA balancing, folded page-table levels, and architecture features. Runtime signal is the boot log line announcing architecture page-table helper validation, followed by absence or presence of `WARN_ON()` splats from this file during late init. Allocation failures in `init_args()` produce `pr_err()` messages and abort the test with `-ENOMEM`.
