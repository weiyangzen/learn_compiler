# Research: sources/linux/arch/mips/mm/highmem.c

## Purpose
This file is the tiny MIPS highmem support shim that exposes the highmem PFN bounds and a TLB-flush helper used by kmap machinery.

## Important APIs/Data Structures
Important globals are `highstart_pfn` and `highend_pfn`, and the exported helper is `kmap_flush_tlb(unsigned long addr)`.

## Control Flow
There is essentially no internal control flow: `kmap_flush_tlb()` delegates directly to `flush_tlb_one(addr)` so the highmem mapping layer can invalidate a single temporary mapping.

## Dependencies
It depends on the generic highmem interfaces plus the MIPS `flush_tlb_one()` primitive. Visible compile-time dependencies include `<linux/compiler.h>`, `<linux/init.h>`, `<linux/export.h>`, `<linux/highmem.h>`, `<linux/sched.h>`, `<linux/smp.h>`, `<asm/fixmap.h>`, `<asm/tlbflush.h>`.

## Integration Points
The file integrates with `init.c`, which computes and validates the highmem PFN bounds, and with the generic highmem/fixmap code that needs an architecture hook to invalidate temporary kmap translations.

## Risks
The logic is simple, but incorrect PFN bounds or a wrong single-address TLB invalidation hook would break temporary highmem mappings in ways that are hard to diagnose because the bug appears only when highmem is actually used.

## Test/Build Signals
Build signals are successful compilation when `CONFIG_HIGHMEM` is enabled and clean symbol export of `kmap_flush_tlb`. Runtime signals are stable temporary highmem mappings and correct teardown of those mappings under load.
