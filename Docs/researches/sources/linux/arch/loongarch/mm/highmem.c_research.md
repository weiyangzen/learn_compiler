# Research: sources/linux/arch/loongarch/mm/highmem.c

## Purpose
This file provides the LoongArch highmem hook used by temporary kmap mappings to flush a single TLB entry after a highmem mapping changes.

## Important APIs/data structures
- `kmap_flush_tlb(unsigned long addr)`: architecture callback exported to highmem code.

## Control flow
- The function is a thin wrapper that calls `flush_tlb_one(addr)`.
- It is exported so generic highmem code can invoke it after changing a temporary kernel mapping.

## Dependencies
- Highmem core declarations from `linux/highmem.h`.
- LoongArch fixmap/TLB interfaces from `asm/fixmap.h` and `asm/tlbflush.h`.

## Integration points
- Used by generic kmap/highmem code for PKMAP or temporary fixed mappings on configurations that enable high memory.
- Ultimately targets the LoongArch TLB invalidation path implemented in `mm/tlb.c`.

## Risks
- Very small file, but correctness depends entirely on `flush_tlb_one()` invalidating the right address granule.
- If highmem is configured incorrectly or the flush primitive changes semantics, stale translations could remain.

## Test/build signals
- Build signal: exported symbol `kmap_flush_tlb`.
- Runtime signal: temporary highmem mappings should observe updated page contents without stale aliases.
