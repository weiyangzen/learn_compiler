# Research: sources/linux/include/asm-generic/fixmap.h

## Purpose
Defines generic fixed virtual mapping helpers and arithmetic for fixmap indices and addresses.

## Important APIs/Data Structures
- Inline functions: `__fix_to_virt`, `virt_to_fix`.
- Macros and aliases: `__fix_to_virt(x)`, `__virt_to_fix(x)`, `FIXMAP_PAGE_NORMAL`, `FIXMAP_PAGE_RO`, `FIXMAP_PAGE_NOCACHE`, `FIXMAP_PAGE_IO`, `FIXMAP_PAGE_CLEAR`, `set_fixmap(idx, phys)`, `clear_fixmap(idx)`, `__set_fixmap_offset(idx, phys, flags)`, `set_fixmap_offset(idx, phys)`, `set_fixmap_nocache(idx, phys)`, `set_fixmap_offset_nocache(idx, phys)`, `set_fixmap_io(idx, phys)`.

## Control Flow
Callers enter through the inline helpers (`__fix_to_virt()`, `virt_to_fix()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `FIXMAP_PAGE_CLEAR`, `FIXMAP_PAGE_IO`, `FIXMAP_PAGE_NOCACHE`, `FIXMAP_PAGE_NORMAL`, `clear_fixmap`, `set_fixmap`.

## Dependencies
- Includes: `<linux/bug.h>`, `<linux/mm_types.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- Many symbols are macro-selected, so include order and architecture override timing can silently change semantics without producing local compile errors.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- MM selftests, hugepage/userfaultfd tests, and boot-time page-table initialization exercise the relevant paths.
