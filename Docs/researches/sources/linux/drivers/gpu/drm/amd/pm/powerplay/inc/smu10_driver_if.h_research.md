# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu10_driver_if.h

## Purpose

`smu10_driver_if.h` defines the SMU10 driver-interface table layouts shared between the host driver and firmware. It covers display/watermark clocks, custom DPM activity-monitor coefficients, and DPM clock/voltage tables.

## Important APIs/data structures

- `SMU10_DRIVER_IF_VERSION` is `0x6`, identifying the ABI version expected by driver and firmware.
- `FloatInIntFormat_t` stores fixed-point values as `value` plus `numFractionalBits`.
- `DSPCLK_e` identifies DCEFCLK, DISPCLK, PIXCLK, PHYCLK, and count.
- `DisplayClockTable_t` stores display clock frequency and VID pairs.
- `WatermarkRowGeneric_t` stores min/max clock, min/max memory clock, watermark setting/type, and padding.
- `Watermarks_t` contains a two-dimensional watermark table indexed by `WM_CLOCK_e` and `NUM_WM_RANGES`, plus MMHub padding.
- `CUSTOM_DPM_SETTING_e`, `DpmActivityMonitorCoeffExt_t`, and `CustomDpmSettings_t` define custom DPM activity monitor coefficients for GFXCLK, CCLK, FCLK variants, and LCLK.
- `DpmClock_t` and `DpmClocks_t` store DCEFCLK, SOCCLK, FCLK, and MEMCLK DPM frequencies and voltages.

## Control flow

This file defines table payloads rather than functions. Driver code fills the tables in host memory, transfers them through SMU table commands, and the firmware interprets watermarks, activity coefficients, and DPM clocks. Readback follows the same structures in reverse.

## Dependencies

The header depends on fixed-width integer types. It does not explicitly pack the structures, so ABI compatibility depends on the natural layout of the used integer fields and padding fields included in the definitions.

## Integration points

The table IDs in `smu10.h`, especially `TABLE_WATERMARKS`, `TABLE_CUSTOM_DPM`, and `TABLE_DPMCLOCKS`, identify where these structures are used. Hardware-manager code can use these layouts when setting display watermarks, custom DPM profiles, and visible DPM clock levels.

## Risks

Because the structures are firmware ABI, field order, sizes, and padding must remain unchanged. `WatermarkRowGeneric_t` comments say `MinClock` and `MaxClock` may be DCFCLK or SOCCLK depending on table index, so consumers must use the correct interpretation. Fixed-point coefficients need consistent `numFractionalBits`, and voltage comments specify millivolts with two fractional bits for `DpmClock_t.Vol`.

## Test/build signals

Build signals include host code compiling against version `0x6`. Runtime signals include `GetDriverIfVersion` matching this version, successful watermark/custom-DPM/DPM-clock table transfers, and display or workload changes using the expected clocks without SMU rejection.
