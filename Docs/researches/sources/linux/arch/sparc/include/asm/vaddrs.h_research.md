# Research: sources/linux/arch/sparc/include/asm/vaddrs.h

## Purpose
SPARC32 virtual-address layout constants for nocache mappings, fixmap space, and vmalloc-like regions.

## Important APIs/Data Structures
- Key macros/constants: `SRMMU_MAXMEM`, `SRMMU_NOCACHE_VADDR`, `SRMMU_MIN_NOCACHE_PAGES`, `SRMMU_MAX_NOCACHE_PAGES`, `SRMMU_NOCACHE_ALCRATIO`, `FIXADDR_TOP`, `FIXADDR_SIZE`, `FIXADDR_START`, and 12 more.

## Control Flow
This header mainly defines how virtual addresses are split into page-table levels and how entries are encoded. The operational flow is compile-time driven: MM code uses the macros and inline helpers here to build, decode, and validate mappings without knowing the raw SPARC bit layout.

## Dependencies
- Direct includes: `<asm/head.h>`, `<asm/kmap_size.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
