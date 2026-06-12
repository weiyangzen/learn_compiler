# Research: sources/linux/drivers/memory/of_memory.c

## Purpose
This file implements OpenFirmware helpers that parse LPDDR2 and LPDDR3 timing, minimum-cycle, and chip-info data from device tree for memory controller drivers. It supplies JEDEC LPDDR2 defaults when LPDDR2 timing data is incomplete.

## Important APIs/Data Structures
Exported APIs are `of_get_min_tck()`, `of_get_ddr_timings()`, `of_lpddr3_get_min_tck()`, `of_lpddr3_get_ddr_timings()`, and `of_lpddr2_get_info()`. They allocate `lpddr2_min_tck`, `lpddr2_timings`, `lpddr3_min_tck`, `lpddr3_timings`, and `lpddr2_info` structures with devm allocation. Internal helpers parse individual LPDDR2/LPDDR3 timing child nodes.

## Control Flow
LPDDR2 minimum tCK parsing reads all required `*-min-tck` properties and falls back to `lpddr2_jedec_min_tck` if any read fails. LPDDR2 timing parsing chooses `jedec,lpddr2-timings`, counts compatible children, allocates an array, fills every entry, and falls back to `lpddr2_jedec_timings` on allocation or parse failure. LPDDR3 paths are similar but return `NULL` rather than JEDEC defaults. LPDDR2 info parsing handles old and new revision properties, converts `io-width` and `density` into JEDEC encodings, determines S2/S4/NVM compatible type, and infers manufacturer ID from compatible vendor prefixes.

## Dependencies
The file depends on OF property/string APIs, devm allocation, exported JEDEC tables from `jedec_ddr_data.c`, and declarations in `of_memory.h`.

## Integration Points
`emif.c` calls the LPDDR2 helpers when parsing a DDR node referenced by an EMIF controller. Other memory drivers can include `of_memory.h` and use the same LPDDR2/LPDDR3 parsers when `CONFIG_OF && CONFIG_DDR` are enabled.

## Risks
The parsing strategy treats any missing timing property as failure for that timing node, which can force broad defaults. LPDDR3 has no fallback table here. Density and width conversions assume power-of-two encoded DT values. Manufacturer inference depends on compatible string prefix conventions.

## Test/Build Signals
Build coverage requires `CONFIG_OF` and `CONFIG_DDR`; stubs are provided otherwise in the header. Runtime tests should cover complete LPDDR2 timing nodes, fallback paths, LPDDR3 failure behavior, and LPDDR2 vendor/density/io-width conversions.
