# Research: sources/linux/arch/powerpc/include/asm/book3s/64/pgtable.h

## Purpose
Main PPC64 Book3S page-table definition layer above the hash/radix specializations. It defines software PTE bits, dynamic page-table geometry, address-space layout, and a large set of inline helpers for generic MM operations.

## Important APIs/Data Structures
Important content includes `_PAGE_*` and `_RPAGE_*` bits, dynamic index/table-size globals, VMALLOC/IO/fixmap layout constants, inclusion of `hash.h` and `radix.h`, atomic helpers like `pte_update()`, access/dirty/write/protnone/soft-dirty helpers, swap encoding, cache-mode helpers, PMD/PUD/P4D conversion helpers, hugepage accessors, invalidate/collapse/deposit helpers, and `map_kernel_page()/vmemmap_create_mapping()`.

## Control Flow
At compile and runtime this header selects between hash and radix helper implementations using `radix_enabled()`, while preserving a single generic-MM-facing API. Many operations are simple inline bit transforms, but update/flush-sensitive helpers branch to the appropriate hash or radix backend and carry special rules for huge PMD/PUD entries and permission upgrades.

## Dependencies
Depends on generic nop4d support, bug/mmdebug/page-table-check infrastructure, hash/radix subheaders, barrier support, and many out-of-line MM functions. Behavior varies with 4K vs 64K base pages, pkeys, THP, soft-dirty, NUMA balancing, and more.

## Integration Points
This is the architecture page-table contract most PPC64 MM code sees. Generic VM, hugetlb, vmemmap, mprotect, ioremap, and fault paths all depend on the helpers and layout decisions made here.

## Risks
It is one of the highest-risk headers in the subset because it multiplexes many configs and two MMU modes behind common helper names. Subtle mistakes in bit masks, flush decisions, or hugepage helper routing can produce widespread memory-management corruption.

## Test/Build Signals
Build signals are broad cross-config compilation success. Runtime confidence comes from boot stability, process mapping correctness, THP/hugetlb behavior, mprotect/userfault semantics, and page-table teardown/update stress on both hash and radix kernels.
