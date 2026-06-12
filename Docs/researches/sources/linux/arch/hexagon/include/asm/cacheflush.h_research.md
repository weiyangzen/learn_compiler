# Research: sources/linux/arch/hexagon/include/asm/cacheflush.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/cacheflush.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_CACHEFLUSH_H`, `LINESIZE`, `LINEBITS`, and `flush_dcache_range`.

## Important APIs/Data Structures
Primary callable surface: `flush_dcache_range`, `flush_icache_range`, `flush_cache_all_hexagon`, `update_mmu_cache_range`, `hexagon_inv_dcache_range`, and `hexagon_clean_dcache_range`. Important types or declarations: `struct vm_fault`, `struct vm_area_struct`, and `struct page`. Important constants/macros: `_ASM_CACHEFLUSH_H`, `LINESIZE`, `LINEBITS`, `flush_dcache_range`, `flush_icache_range`, `update_mmu_cache`, `copy_to_user_page`, and `copy_from_user_page`. Direct dependencies exposed in the file include `linux/mm_types.h`, and `asm-generic/cacheflush.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `linux/mm_types.h`, and `asm-generic/cacheflush.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_CACHEFLUSH_H`, `LINESIZE`, `LINEBITS`, and `flush_dcache_range` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
