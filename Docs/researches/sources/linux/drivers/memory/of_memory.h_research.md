# Research: sources/linux/drivers/memory/of_memory.h

## Purpose
This header declares the OpenFirmware DDR parsing helpers implemented in `of_memory.c` and provides safe no-op stubs when OF or DDR support is disabled.

## Important APIs/Data Structures
The declared APIs return LPDDR2/LPDDR3 timing and information structures defined in `jedec_ddr.h`: `of_get_min_tck()`, `of_get_ddr_timings()`, `of_lpddr3_get_min_tck()`, `of_lpddr3_get_ddr_timings()`, and `of_lpddr2_get_info()`.

## Control Flow
There is no runtime flow in the enabled case beyond declarations. In the disabled case, inline stubs return `NULL` for every helper, allowing callers to compile without OF/DDR parsing support.

## Dependencies
The declarations are conditional on `CONFIG_OF && CONFIG_DDR`. The header assumes the relevant LPDDR structures and `struct device_node`/`struct device` declarations are visible through including contexts.

## Integration Points
`emif.c` includes this header to parse LPDDR2 DDR nodes. Any other controller driver can use the same API while preserving compile coverage for non-OF or non-DDR configurations.

## Risks
The header guard closing comment has a minor naming mismatch, but the macro itself is consistent. Callers must handle `NULL` returns because the stub path and several parser failures use `NULL` to signal unavailable data.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_OF && CONFIG_DDR` both enabled and disabled. Runtime validation belongs to `of_memory.c` users and should verify graceful fallback when stubs return `NULL`.
