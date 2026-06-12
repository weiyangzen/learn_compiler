# Research: sources/linux/arch/arm/mm/mmap.c

## Purpose
- Implements ARM-specific virtual-address selection and physical mmap validation, including cache-color alignment for aliasing caches and top-down fallback behavior.

## Important APIs/Data Structures
- `arch_get_unmapped_area` and `arch_get_unmapped_area_topdown`.
- Validation helpers `valid_phys_addr_range` and `valid_mmap_phys_addr_range`.
- Macro `COLOUR_ALIGN` used to enforce cache-color compatible placement.

## Control Flow
- The unmapped-area helpers evaluate fixed-address requests first, then choose bottom-up or top-down search behavior using `vm_unmapped_area` style helpers and cache-color alignment rules when shared-memory aliasing concerns apply.
- Color alignment is applied only where the ARM cache topology requires it, keeping shared mappings congruent across aliases.
- The phys-range validators restrict `/dev/mem`-style mappings to ranges the architecture considers safe and representable.

## Dependencies
- Uses generic MM/VMA helpers, process personality/randomization support, I/O headers, and `asm/cachetype.h` for aliasing behavior.
- Depends on architecture virtual layout constants such as `TASK_SIZE`/module boundaries from included headers.

## Integration Points
- Called from the generic mmap subsystem when userspace requests new mappings.
- Helps prevent cache aliasing issues for shared mappings on CPUs with color-sensitive caches.

## Risks
- Address-placement bugs show up as either user-visible mmap failures or subtle aliasing/coherency issues in shared mappings.
- Top-down versus bottom-up fallback must stay consistent with generic MM expectations or userspace ABI can regress.

## Test/Build Signals
- Runtime signals include altered mmap layout, unexpected `MAP_FIXED` rejections, or alias-related shared-memory corruption on affected CPUs.
