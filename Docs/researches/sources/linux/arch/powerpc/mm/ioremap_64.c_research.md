# Research: sources/linux/arch/powerpc/mm/ioremap_64.c

## Purpose
Implements the 64-bit PowerPC backend for `ioremap`, handling both early fixed-range mappings and normal vmalloc-based MMIO mappings.

## Important APIs and Data Structures
- Provides `__ioremap_caller()` and exported `iounmap()`.
- Uses `ioremap_bot` as an ascending early allocator watermark.
- Rejects mappings using the `H_PAGE_4K_PFN` bit because that special encoding is unsupported in this path.

## Control Flow
The backend page-aligns the request, rejects zero-size or null-physical-base mappings, and uses `generic_ioremap_prot()` once slab/vmalloc are available. During early boot it warns, maps the pages with `early_ioremap_range()`, returns the current `ioremap_bot + offset`, and then advances `ioremap_bot` upward by the mapping size plus a guard page.

`iounmap()` becomes a no-op before slab/vmalloc initialization and otherwise delegates to `generic_iounmap()`.

## Dependencies
Depends on generic IO/vmalloc infrastructure and the shared `early_ioremap_range()` helper. The path is simpler than 32-bit because it does not consult BAT/TLBCAM block mappings.

## Integration Points
All 64-bit `ioremap*` calls eventually resolve here through the common front-end. Early boot code that still needs device mappings depends on this file’s `ioremap_bot` progression matching later vmalloc assumptions.

## Risks
The early allocator and later vmalloc region must not overlap, so `ioremap_bot` management is critical. The explicit rejection of `H_PAGE_4K_PFN` also means callers must not assume the backend can encode that special mapping hack.

## Test and Build Signals
`iounmap()` is exported. The key runtime branch is `slab_is_available()`, which separates early boot from normal operation.
