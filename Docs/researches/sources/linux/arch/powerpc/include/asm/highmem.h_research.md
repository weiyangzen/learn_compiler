# Research: sources/linux/arch/powerpc/include/asm/highmem.h

## Purpose
Defines PowerPC highmem mapping layout and local kmap behavior. It explains how PKMAP and FIXMAP share page-table space and how temporary mappings are flushed.

## Important APIs/Data Structures
- `pkmap_page_table` is the exported PTE table backing permanent kmap slots.
- `PKMAP_ORDER`, `LAST_PKMAP`, `PKMAP_BASE`, `PKMAP_NR()`, and `PKMAP_ADDR()` define the slot geometry.
- `arch_kmap_local_set_pte()`, `arch_kmap_local_post_map()`, and `arch_kmap_local_post_unmap()` customize local-kmap behavior.

## Control Flow
- Build-time page-size selection determines how many PKMAP slots fit under the fixmap region.
- Local-kmap code installs a PTE with `__set_pte_at()`, then flushes the local TLB after map or unmap.
- Global highmem code uses the derived slot macros to manage permanent PKMAP entries.

## Dependencies
- Depends on `asm/fixmap.h`, `asm/page.h`, and `asm/cacheflush.h`.
- Only relevant for kernels built with `CONFIG_HIGHMEM`.

## Integration Points
- Generic highmem and kmap-local code consume this header's geometry and flush hooks.
- The fixmap layout must remain consistent with the virtual-address definitions in `fixmap.h`.

## Risks
- Slot-size math changes can break PKMAP placement relative to fixmap.
- Missing TLB flushes would leave stale mappings visible on the local CPU.
- Page-size-specific assumptions mean regressions may only appear on non-4K PPC builds.

## Test/Build Signals
- Compile-time signals come from page-size and highmem configuration coverage.
- Runtime issues show up in highmem access, temporary mappings, and TLB-coherency bugs under memory pressure.
