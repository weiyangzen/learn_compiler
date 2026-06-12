# Research: sources/linux/arch/arm64/include/asm/page.h

## Purpose
Defines the arm64 page-copying and page-allocation helpers that sit above raw page definitions, including MTE-aware defaults for VMA data flags.

## Important APIs/Data Structures
Important interfaces are `copy_page()`, `clear_page()`, `copy_user_highpage()`, `copy_highpage()`, `vma_alloc_zeroed_movable_folio()`, `tag_clear_highpages()`, `copy_user_page`, `pgtable_t`, `pfn_is_map_memory()`, and `VMA_DATA_DEFAULT_FLAGS`.

## Control Flow
This header mostly declares architecture overrides that the MM core may call when copying anonymous pages, preparing user pages, or allocating movable folios. At the bottom it selects default VMA data flags, appending `VMA_MTE_ALLOWED_BIT` when arm64 MTE is enabled so ordinary data mappings can opt into tagging where supported.

## Dependencies
Depends on `page-def.h`, page-table type definitions, `memory.h`, and optional arm64 MTE support.

## Integration Points
Used by the generic MM subsystem for high-page copy/clear operations, folio allocation hooks, and VMA default flag computation on arm64.

## Risks
These hooks are hot MM paths. Behavioral mismatches around page copying, clearing, or MTE flag defaults can corrupt memory contents or expose incorrect tagging semantics to user mappings.

## Test/Build Signals
Signals are successful page-copy tests, stable anonymous-memory behavior, and correct MTE VMA defaults in MTE-enabled kernels.
