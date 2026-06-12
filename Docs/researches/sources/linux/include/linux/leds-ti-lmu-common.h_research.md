# Research: sources/linux/include/linux/leds-ti-lmu-common.h

## Purpose
`leds-ti-lmu-common.h` declares shared helpers and state for Texas Instruments LMU LED/backlight drivers.

## Important APIs/Data Structures
Constants define 11-bit brightness bit placement and maximum brightness values for 8-bit and 11-bit devices. `struct ti_lmu_bank` stores the regmap, max brightness, LSB/MSB brightness registers, runtime ramp register, and ramp-up/ramp-down times. Helper functions set brightness, set ramp registers, and parse ramp or brightness-resolution properties from firmware nodes.

## Control Flow
Drivers populate a `ti_lmu_bank`, parse firmware properties with `ti_lmu_common_get_*()`, then call `ti_lmu_common_set_brightness()` and `ti_lmu_common_set_ramp()` to write shared register formats through regmap.

## Dependencies
It includes delay, device, init, LED, module, regmap, slab, and `uapi/linux/uleds.h` headers. Firmware-node parsing depends on the device property API.

## Integration Points
Multiple TI LMU-family drivers use this common layer to avoid duplicating brightness-resolution and ramp handling. It integrates with the LED class, regmap-backed devices, and firmware descriptions.

## Risks
Brightness register layout differs by device resolution; wrong `max_brightness` or register selection can write invalid values. Ramp timings from firmware need bounds checking. Shared helpers must preserve chip-specific behavior outside the common bank fields.

## Test/Build Signals
Build with TI LMU LED drivers. Runtime signals include firmware parsing, 8-bit and 11-bit brightness writes, ramp programming, and regmap error propagation.
