# Research: sources/linux/drivers/leds/leds-ti-lmu-common.c

## Purpose
This file provides exported helper functions shared by TI LMU LED drivers for brightness register updates, ramp timing configuration, and firmware property parsing.

## Important APIs/Data Structures
The helpers operate on `struct ti_lmu_bank` from `linux/leds-ti-lmu-common.h`. The file defines a 16-entry `ramp_table` and exports `ti_lmu_common_set_brightness()`, `ti_lmu_common_set_ramp()`, `ti_lmu_common_get_ramp_params()`, and `ti_lmu_common_get_brt_res()`.

## Control Flow
Brightness updates write either 8-bit brightness directly or split 11-bit brightness across LSB and MSB registers. Ramp updates convert requested microsecond values to nearest ramp-table indices and write packed up/down nibbles. Property helpers read `ramp-up-us`, `ramp-down-us`, and `ti,brightness-resolution`, applying warnings or clamping/defaults.

## Dependencies
The file depends on regmap through the `ti_lmu_bank` structure, firmware node/property APIs, and exported kernel symbols for use by other modules.

## Integration Points
TI LMU per-chip LED drivers call these helpers after filling register addresses and regmap pointers in their bank structures. Device tree properties can be specified at the device or child level for brightness resolution.

## Risks
Missing ramp properties only warn and leave zero values, disabling ramping. Brightness resolution values above 11-bit are silently clamped. The helper assumes bank register fields are initialized correctly by callers.

## Test/Build Signals
Build signals include successful export and linkage by TI LMU LED drivers. Unit-style checks should cover 8-bit versus 11-bit brightness writes, ramp index rounding, missing properties, and over-range brightness-resolution clamping.
