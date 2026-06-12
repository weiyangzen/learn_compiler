# Research: sources/linux/arch/x86/include/asm/agp.h

## Purpose
This header provides x86 AGP/GART cache-coherency helpers for pages temporarily aliased through uncacheable AGP mappings.

## Important APIs/Data Structures
- `map_page_into_agp(page)` marks a page uncached with `set_pages_uc()`.
- `unmap_page_from_agp(page)` restores write-back caching with `set_pages_wb()`.
- `flush_agp_cache()` performs `wbinvd()`.

## Control Flow
- AGP/GART code uses these macros when exposing normal memory through the GART alias region to avoid conflicting cacheability attributes.

## Dependencies
- Depends on page-table/cacheflush helpers from `<linux/pgtable.h>` and `<asm/cacheflush.h>`.

## Integration Points
- Serves x86 AGP support and any code that still needs these legacy coherency primitives.

## Risks
- Misuse can create cache-attribute aliasing problems and data corruption on affected CPUs.
- `wbinvd()` is heavy, so this interface trades simplicity for cost.

## Test/Build Signals
- Runtime validation is largely legacy hardware behavior: stable AGP/GART mappings without corruption.
