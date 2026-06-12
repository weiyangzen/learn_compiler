# Research: sources/linux/arch/mips/dec/prom/memory.c

## Purpose
- Discovers physical memory for DEC systems using either brute-force PMAX probing or REX firmware bitmaps, then frees PROM-reserved memory after boot.

## Important APIs and Data Structures
- `mem_err` records whether the temporary PMAX exception handler trapped during probing.
- `pmax_setup_memory_region()` probes memory in 4 MB steps with a temporary exception vector.
- `rex_setup_memory_region()` walks a firmware bitmap and emits memblock ranges.
- `prom_meminit()` chooses the strategy; `prom_free_prom_memory()` returns unused low memory to the kernel.

## Control Flow
- Non-REX systems temporarily replace the general-exception vector with `genexcept_early`, probe KSEG1 memory until a fault occurs, restore the original handler, and add the discovered range to memblock.
- REX systems ask firmware for a memory bitmap and coalesce contiguous full-page runs into memblock regions.
- Later, `prom_free_prom_memory()` frees pages below the kernel image while preserving the first page and, optionally, LANCE DMA space on IOASIC systems.

## Dependencies
- Depends on early exception support, memblock, PROM callbacks, and machine-type knowledge for the IOASIC/LANCE reservation.

## Integration Points
- Called from `prom/init.c` before machine identification finishes.

## Risks
- The PMAX probe path is intentionally heuristic and bounded by assumptions about minimum and maximum RAM sizes.
- Bitmap parsing only adds full sets of pages and is described in comments as simplistic.

## Test/Build Signals
- Signals include accurate memblock layout on both PMAX and REX systems and safe freeing of unused PROM memory.
