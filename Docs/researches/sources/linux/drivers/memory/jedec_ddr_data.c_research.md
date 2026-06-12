# Research: sources/linux/drivers/memory/jedec_ddr_data.c

## Purpose
This source provides JEDEC-derived LPDDR2 addressing and AC timing tables, the default LPDDR2 minimum tCK table, and a manufacturer-ID-to-name helper.

## Important APIs/Data Structures
It defines and exports `lpddr2_jedec_addressing_table`, `lpddr2_jedec_timings`, `lpddr2_jedec_min_tck`, and `lpddr2_jedec_manufacturer()`. The timing table covers LPDDR2 speed bins 400, 533, 800, and 1066, with values expressed in Hz, picoseconds, or nanoseconds according to the structure fields. The addressing table maps LPDDR2 density/type combinations to bank count, refresh interval, and tRFC.

## Control Flow
There is no initialization logic. Consumers directly reference exported tables. `lpddr2_jedec_manufacturer()` is a switch over JEDEC manufacturer IDs and returns `"invalid"` for unknown values.

## Dependencies
The file depends on `jedec_ddr.h` for constants and structure definitions and `<linux/export.h>` for exported symbols.

## Integration Points
`of_memory.c` falls back to `lpddr2_jedec_timings` and `lpddr2_jedec_min_tck` when device-tree timing data is incomplete. `emif.c` uses the addressing table to compute ZQ and temperature alert register values.

## Risks
The table contents are hardware timing authority; incorrect values can cause unstable memory operation. The comments identify standards sections, but there is no runtime validation of table-derived values against controller field widths beyond downstream driver checks. Unknown manufacturer IDs intentionally degrade to a string rather than an error.

## Test/Build Signals
Build signals are successful symbol exports and inclusion by EMIF/OF helpers. Runtime confidence comes from systems that boot using default JEDEC LPDDR2 timings and from tests that compare parsed manufacturer IDs with expected strings.
