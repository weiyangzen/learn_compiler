# Research: sources/linux/drivers/leds/leds-sc27xx-bltc.c

## Purpose
This file implements the Spreadtrum SC27xx breathing light controller driver. It registers up to three LED channels and supports both direct brightness and four-stage breathing patterns.

## Important APIs/Data Structures
`struct sc27xx_led` stores each LED's fwnode, class device, parent private state, line index, and active flag. `struct sc27xx_led_priv` holds the regmap, base offset, mutex, and fixed LED array. Register helpers compute per-line offsets and update duty, curve, and control registers through regmap.

## Control Flow
`sc27xx_led_probe()` validates child count, reads the controller `reg` base, gets the parent regmap, marks active child channels by `reg`, and calls `sc27xx_led_register()`. Registration enables BLTC/RTC clocks and RGB power, then registers each active LED with brightness and pattern callbacks. Brightness writes either disable the line or programs duty and enables run/type bits. Pattern set requires exactly four tuples, aligns each duration to 125 ms steps, writes rise/high/fall/low curve registers, updates duty from the high stage, and enables breathing mode.

## Dependencies
The driver depends on platform devices, OF child parsing, parent PMIC regmap, mutexes, and the LED pattern API. It matches `sprd,sc2731-bltc`.

## Integration Points
The parent device supplies the regmap. Child DT nodes define channels. LED class pattern trigger integration is explicit through `default_trigger = "pattern"` and `pattern_set`/`pattern_clear`.

## Risks
Pattern semantics are strict: length must be exactly four, and brightness is taken from tuple 1. Some `regmap_write()` calls in pattern clear do not check errors before the final control update. Duration values are modified in the caller-provided pattern array after clamping. Mutex destruction depends on remove and probe error paths.

## Test/Build Signals
Build requires regmap and LED pattern support. Runtime tests should cover invalid child counts, duplicate/out-of-range `reg`, direct brightness, pattern length validation, duration clamping, and register writes for all three channels.
