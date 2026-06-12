# Research: sources/linux/drivers/video/fbdev/via/tblDPASetting.h

## Purpose
`tblDPASetting.h` declares pixel-clock thresholds, DPA range enum values, and external DPA setting tables used by VIA LVDS skew tuning.

## Important APIs/Data Structures
It defines thresholds `DPA_CLK_30M`, `DPA_CLK_50M`, `DPA_CLK_70M`, `DPA_CLK_100M`, and `DPA_CLK_150M`, enum `DPA_RANGE`, and extern arrays for VT3324, VT3327, and VT3364 `struct GFX_DPA_SETTING` tables.

## Control Flow
No logic executes here. The enum provides stable indexes for the table lookup performed by `vt1636.c`.

## Dependencies
It includes `global.h` for the `GFX_DPA_SETTING` type and driver-wide hardware definitions.

## Integration Points
`vt1636.c` uses the thresholds indirectly through `get_clk_range_index()` and table externs to patch graphics DPA registers for external LVDS transmitters.

## Risks
Changing threshold values or enum order would retune all VT1636 skew patches. Array-size inconsistencies are possible because one extern has unspecified length while others declare `[6]`.

## Test/Build Signals
Compilation catches missing extern definitions or struct mismatches. Hardware tests should exercise clocks below 30 MHz, between ranges, and above 150 MHz to verify the selected table row remains correct.
