# Research: sources/linux/arch/sparc/prom/memory.c

## Purpose
Discovers available physical memory from PROM data structures and normalizes the result into the `sp_banks` array used by early SPARC32 memory setup.

## Important APIs/Data Structures
- Version-specific helpers: `prom_meminit_v0()` and `prom_meminit_v2()`.
- Main entry point: `prom_meminit()`.
- Important structure: `sp_banks[]` entries of `struct sparc_phys_banks`.

## Control Flow
- The file selects a PROM-specific enumeration path, copies base and size information into `sp_banks`, sorts the array by base address, installs a sentinel entry, and masks each bank size down to page granularity.

## Dependencies
- Depends on `prom_vers`, `romvec`, PROM device-tree accessors, and generic `sort()`.

## Integration Points
- Supplies the physical-memory layout that later boot memory and page allocator setup consume on SPARC32.

## Risks
- Early-memory code is unforgiving: wrong bank ordering or size normalization can poison all later allocator state.
- Static array sizing also assumes the firmware-reported bank count stays within the expected bounds.

## Test/Build Signals
- Runtime signal is a sorted, page-aligned `sp_banks` table with a proper sentinel for later consumers.
