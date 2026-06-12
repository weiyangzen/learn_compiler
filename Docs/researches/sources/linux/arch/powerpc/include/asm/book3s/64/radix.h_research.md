# Research: sources/linux/arch/powerpc/include/asm/book3s/64/radix.h

## Purpose
Provides the common PPC64 radix-MMU page-table interface and helpers above the 4K/64K layout constants. It defines radix-specific valid/bad bits, address layout, atomic PTE updates, hugepage helpers, and vmemmap mapping hooks.

## Important APIs/Data Structures
Important pieces include `RADIX_PTE_NONE_MASK`, `RADIX_*_VAL_BITS`, bad-bit masks, address-space constants like `RADIX_KERN_VIRT_START`, update helpers `__radix_pte_update()` and `radix__pte_update()`, equality/none checks, hugepage helpers such as `radix__pmd_trans_huge()` and `radix__pmdp_collapse_flush()`, kernel/vmemmap mapping functions, and section-mapping helpers.

## Control Flow
Compile-time selection imports the 4K or 64K radix geometry, then inline update helpers perform compare-exchange style PTE updates and route hugepage operations to radix-specific out-of-line functions. The file also exposes mode-specific helpers for kernel mapping and vmemmap population/removal.

## Dependencies
Depends on `asm-const.h`, `cmpxchg.h`, the selected radix geometry header, radix TLB flush interfaces, CPU feature tests, and multiple out-of-line MM functions. It is radix-only infrastructure, even though higher layers may compile both radix and hash support.

## Integration Points
Used by the top-level PPC64 pgtable layer to provide radix implementations of generic page-table and hugepage operations. It also ties into kernel linear-map and vmemmap setup during boot and hotplug-like memory operations.

## Risks
Atomic PTE update correctness and hugepage helper routing are the main risk areas. Because radix and hash share higher-level wrapper names, inconsistencies here can be hard to isolate without mode-aware debugging.

## Test/Build Signals
Build signals are successful radix-only and mixed-capability compilation. Runtime signals are correct page faults, permission updates, hugepage handling, and vmemmap/section mapping on radix-enabled systems.
