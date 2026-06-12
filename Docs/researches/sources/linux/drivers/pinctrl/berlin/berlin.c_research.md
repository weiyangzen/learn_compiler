# Research: sources/linux/drivers/pinctrl/berlin/berlin.c

## Purpose
This file is the shared Marvell Berlin pinctrl core. It converts SoC descriptor tables into pinctrl functions/groups, parses device-tree mux states, and programs mux bits through a regmap.

## Important APIs/Data Structures
`struct berlin_pinctrl` stores the regmap, device, selected `berlin_pinctrl_desc`, dynamically built `pinfunction` array, and registered pinctrl device. The public entry points are `berlin_pinctrl_probe()` for parent-syscon-backed controllers and `berlin_pinctrl_probe_regmap()` for callers that already created a regmap. Core callbacks are `berlin_pinctrl_ops` and `berlin_pinmux_ops`.

## Control Flow
Probe stores the descriptor and regmap, then `berlin_pinctrl_build_state()` counts possible functions, allocates a temporary function table, deduplicates function names across all groups, shrinks the array, and fills each function's group list. Device-tree parsing requires `function` and `groups` properties, reserves maps, and adds mux maps for each group. `berlin_pinmux_set()` finds the requested function in the selected group, computes a GENMASK from group lsb/width, and calls `regmap_update_bits()`.

## Dependencies
The core depends on Linux pinctrl, pinmux, OF helpers, syscon-to-regmap lookup, regmap, platform devices, and pinctrl utility helpers. It relies on descriptor definitions from `berlin.h` and on SoC files to provide valid group/function tables.

## Integration Points
All listed Berlin SoC descriptor files call either `berlin_pinctrl_probe()` or `berlin_pinctrl_probe_regmap()`. Device-tree pinctrl states integrate through the `function` and `groups` properties. Register writes go through regmap, either from a parent syscon or from a direct MMIO regmap supplied by AS370/BG4CT.

## Risks
The maximum-function calculation is intentionally oversized and then shrunk; allocation and cleanup paths must preserve function/group data. Function grouping is string-based, so descriptor typos create separate functions. `berlin_pinmux_set()` trusts descriptor bit ranges; invalid widths or offsets can corrupt neighboring mux fields. The device-tree parser returns errors for missing `function` or `groups`, so bindings must be strict.

## Test/Build Signals
Build signal is successful compilation of `berlin.o` with any Berlin SoC option. Runtime signals are successful pinctrl registration, debugfs function/group listings matching descriptors, successful parsing of device-tree states, and correct regmap bit updates when changing mux functions.
