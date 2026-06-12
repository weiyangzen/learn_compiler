# Research: sources/linux/arch/microblaze/kernel/misc.S

## Purpose
Implements raw TLB invalidation helpers for the MicroBlaze MMU.

## Important APIs/Data Structures
Defines `_tlbia` for flushing most TLB entries and `_tlbie` for invalidating the entry covering one virtual address. Uses the global `tlb_skip` value to preserve pinned entries.

## Control Flow
`_tlbia` loads `tlb_skip`, loops through TLB indices from that point to the architecture maximum, and clears `rtlbhi` entries to invalidate them, followed by an `mbar`. `_tlbie` performs a TLB search using `rtlbsx`, reads back the matching index, invalidates it if found, and returns.

## Dependencies
Depends on MMU register semantics, `MICROBLAZE_TLB_SIZE`, and a global `tlb_skip` policy defined elsewhere.

## Integration Points
Used by page-table and TLB-management code, including `map_page()`/`iounmap()` flows and fault handling.

## Risks
The code intentionally avoids invalidating pinned bootstrap/kernel mappings. A wrong `tlb_skip` value could either preserve stale mappings or destroy essential kernel translations.

## Test/Build Signals
Runtime signal is stable MMU behavior after mapping changes. Build signal is exposure of `_tlbia` and `_tlbie` as assembly functions.
