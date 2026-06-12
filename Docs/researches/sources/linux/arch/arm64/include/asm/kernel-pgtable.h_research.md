# Research: sources/linux/arch/arm64/include/asm/kernel-pgtable.h

## Purpose
Defines the early arm64 kernel and idmap page-table sizing model used before the full MMU setup is available. It computes how many top-level and subordinate tables must be reserved for the swapper mappings, initial identity map, and device-tree coverage, with special handling for relocatable kernels and block-mapping alignment.

## Important APIs/Data Structures
Key macros are `SWAPPER_BLOCK_SHIFT`, `SWAPPER_PGTABLE_LEVELS`, `INIT_IDMAP_PGTABLE_LEVELS`, `SPAN_NR_ENTRIES()`, `EARLY_ENTRIES()`, `EARLY_PAGES()`, `INIT_DIR_SIZE`, `INIT_IDMAP_DIR_SIZE`, and the extra-page constants keyed off `SEGMENT_ALIGN`. The file’s data model is compile-time only: it converts VA span and page-table geometry from `pgtable-hwdef.h` and boot layout symbols such as `KIMAGE_VADDR`, `_end`, and `kimage_limit` into reservation counts.

## Control Flow
The control flow is preprocessor-driven. First it decides whether early swapper mappings can use PMD-sized blocks or must fall back to page granularity. From that choice it derives how many translation levels are effectively needed, then expands span-count helpers to estimate the number of page-table pages required for the kernel image, the initial idmap, and an FDT-only idmap. If segment boundaries can split block mappings, it reserves extra tables so early boot code can create the necessary fragments safely.

## Dependencies
Depends on `asm/boot.h` for image layout symbols and boot constraints, `asm/pgtable-hwdef.h` for translation-level math, and `asm/sparsemem.h` plus page-size configuration macros. The values also implicitly depend on link-time kernel image symbols and relocation configuration.

## Integration Points
Consumed by early MMU setup code and assembly/C boot paths that allocate the initial swapper and idmap directories before the allocator is running. Its constants must stay aligned with the virtual layout in `memory.h` and the translation geometry in `pgtable-hwdef.h`.

## Risks
Mistakes here under-size the earliest page-table pools, which can cause boot-time corruption or hard hangs before diagnostics exist. The most fragile cases are relocatable kernels and page-size configurations that prevent large block mappings, because the extra-table accounting changes subtly.

## Test/Build Signals
Build signals are mostly compile-time: the macros must evaluate cleanly for all page-size and relocation configs. Runtime confidence comes from successful early boot on 4K/16K/64K kernels, correct FDT access during bring-up, and lack of early page-table allocation overruns when booting relocatable images.
