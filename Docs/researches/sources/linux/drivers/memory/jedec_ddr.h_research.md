# Research: sources/linux/drivers/memory/jedec_ddr.h

## Purpose
This header defines JEDEC DDR and LPDDR constants, timing structures, addressing structures, mode-register encodings, and LPDDR2/LPDDR3 data contracts shared by memory controller drivers and OF parsers.

## Important APIs/Data Structures
It defines density, type, I/O width, row/column/bank, refresh, tRFC, and mode-register constants. `struct lpddr2_addressing`, `struct lpddr2_timings`, and `struct lpddr2_min_tck` model LPDDR2 geometry and timing values. `union lpddr2_basic_config4` decodes MR8-style basic configuration. `struct lpddr2_info` represents parsed chip identity and revision information. LPDDR3 equivalents are `struct lpddr3_timings` and `struct lpddr3_min_tck`.

## Control Flow
The header has no executable flow. It declares exported LPDDR2 JEDEC tables and the `lpddr2_jedec_manufacturer()` name lookup implemented in `jedec_ddr_data.c`.

## Dependencies
It depends only on `<linux/types.h>` and is intended to be included by C code in memory controller drivers and device-tree parsing helpers.

## Integration Points
`emif.c` uses LPDDR2 type, density, timing, MR4, and addressing constants. `of_memory.c` fills these structures from device tree and falls back to the declared JEDEC tables. Any driver using LPDDR3 OF timings consumes the LPDDR3 structures from this header.

## Risks
The numeric encodings are part of cross-file ABI inside the kernel; conversions from device-tree values depend on these constants matching controller expectations. `NUM_DDR_ADDR_TABLE_ENTRIES` is 11 while the current LPDDR2 table has fewer initialized rows, so index calculations must stay within populated entries for supported types/densities.

## Test/Build Signals
Build coverage comes from all users compiling against the structure layouts and extern declarations. Runtime validation is indirect through successful DDR timing parsing, EMIF setup, and manufacturer-name reporting.
