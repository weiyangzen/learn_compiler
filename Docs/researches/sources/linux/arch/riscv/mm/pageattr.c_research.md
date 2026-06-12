# Research: sources/linux/arch/riscv/mm/pageattr.c

## Purpose
This file implements RISC-V kernel page-attribute changes such as read-only, writable, executable, and direct-map validity transitions. It is the architecture backend for `set_memory_*()` and related helpers, including the extra work needed on 64-bit RISC-V to keep linear-map aliases coherent with vmalloc/module mappings.

## Important APIs/Data Structures
`struct pageattr_masks` carries the PTE bits to set and clear during a walk. `pageattr_ops` supplies `mm_walk` callbacks for leaf `p4d`, `pud`, `pmd`, and `pte` entries, all of which rewrite page-table values through `set_pageattr_masks()`. On 64-bit builds, `split_linear_mapping()` and its `__split_linear_mapping_*()` helpers break huge linear-map entries into lower-level tables so alias protections can be changed at page granularity.

## Control Flow
The entry point is `__set_memory()`. It locks `init_mm`, calculates the target range, and on 64-bit systems first finds and updates any linear-map alias: vmalloc/module mappings are resolved through `find_vm_area()` and `area->pages[]`, while kernel and direct-map addresses use `lm_alias()` or the range directly. Before rewriting protections, the code may split huge linear mappings down to smaller leaves. It then walks the alias range and the original range with `walk_kernel_page_table_range()`, rewrites leaf entries, unlocks, and flushes TLBs. The public helpers (`set_memory_ro()`, `set_memory_rw()`, `set_memory_x()`, `set_direct_map_*()`) are thin wrappers selecting masks. Separate debug-pagealloc code toggles `_PAGE_PRESENT` in existing mappings, and `kernel_page_present()` performs a manual multilevel presence walk.

## Dependencies
The implementation depends on the generic page walker API, kernel page-table helpers, vmalloc metadata, and RISC-V TLB flush functions. The 64-bit alias logic depends on architectural distinctions among vmalloc, kernel image, and linear mapping address regions. The huge-mapping split path allocates new page-table pages with `alloc_page(GFP_KERNEL)` and assumes the current mapping format used by the linear map.

## Integration Points
This file is the bridge between generic kernel permission-management APIs and RISC-V page tables. It participates in module/vmalloc permission hardening, direct-map invalidation, debug page allocation, and any caller that relies on `ARCH_HAS_SET_MEMORY` or `ARCH_HAS_SET_DIRECT_MAP` semantics. The linear alias handling is especially important for text/data permission changes on mappings backed by normal RAM.

## Risks
The largest risk is alias inconsistency: changing a vmalloc or kernel mapping without updating the linear alias would leave contradictory permissions. The split path is also delicate because it converts large mappings into lower-level tables while other CPUs may still observe them, hence the `smp_wmb()` barriers and broad TLB flushes. The vmalloc path assumes `find_vm_area()` and `area->pages[]` are valid for the supplied address range; misuse would produce wrong linear aliases.

## Test/Build Signals
Key build-time signals are `CONFIG_64BIT`, `CONFIG_DEBUG_PAGEALLOC`, and the exported `set_memory_*()`/direct-map entry points expected by generic MM code. Runtime confidence comes from successful module/text permission changes, debug-pagealloc behavior, and absence of alias-related faults after vmalloc or direct-map protection transitions.
