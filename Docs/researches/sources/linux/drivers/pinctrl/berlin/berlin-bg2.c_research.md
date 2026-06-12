# Research: sources/linux/drivers/pinctrl/berlin/berlin-bg2.c

## Purpose
This file provides Marvell Berlin BG2 pinmux descriptor data and a platform driver wrapper. It defines SoC and system-manager mux groups and binds compatible strings to the shared Berlin pinctrl core.

## Important APIs/Data Structures
The main data is `berlin2_soc_pinctrl_groups[]` and `berlin2_sysmgr_pinctrl_groups[]`, built with `BERLIN_PINCTRL_GROUP()` and `BERLIN_PINCTRL_FUNCTION()` macros. `berlin2_soc_pinctrl_data` and `berlin2_sysmgr_pinctrl_data` wrap those arrays as `struct berlin_pinctrl_desc`. `berlin2_pinctrl_match[]` maps `marvell,berlin2-soc-pinctrl` and `marvell,berlin2-system-pinctrl` to the descriptors.

## Control Flow
At probe, `device_get_match_data()` selects the descriptor for the matched compatible string, then `berlin_pinctrl_probe()` performs the common regmap lookup, function aggregation, and pinctrl registration. The driver is registered with `builtin_platform_driver()`.

## Dependencies
The file depends on `berlin.h`, platform-driver helpers, OF device matching, and the common implementation in `berlin.c`. Hardware register access is indirect through the shared regmap-backed core.

## Integration Points
Device-tree nodes with BG2 compatible strings instantiate this platform driver. The group/function names in the descriptor arrays become the names consumed by pinctrl states. The parent syscon node supplies the regmap through the common `berlin_pinctrl_probe()` path.

## Risks
The descriptor arrays encode bit offsets, widths, mux values, and function names by table data; errors here program wrong mux bits with no extra validation. SoC and system-manager groups have separate register spaces, so compatible-to-descriptor mapping must remain correct. Unknown placeholder functions are represented by empty macro entries and must remain terminators-safe.

## Test/Build Signals
Build signal is inclusion of `berlin-bg2.o` when `CONFIG_PINCTRL_BERLIN_BG2` is enabled. Runtime validation is successful probe for both BG2 compatible strings and correct pinctrl state application for representative SoC and system-manager groups.
