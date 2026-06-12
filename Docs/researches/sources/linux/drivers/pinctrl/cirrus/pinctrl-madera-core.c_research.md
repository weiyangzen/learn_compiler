# Research: sources/linux/drivers/pinctrl/cirrus/pinctrl-madera-core.c

## Purpose
This file is the shared pinctrl implementation for Cirrus Logic Madera codecs. It provides common pin/group enumeration, mux selection, GPIO request/direction integration, generic pin configuration, platform-data mappings, and chip selection for CS47L15/35/85/90/92-family descriptor tables.

## Important APIs/Data Structures
`madera_pins[]` declares up to 40 GPIO-style pins. `madera_pin_single_group_names[]` and `madera_pin_single_group_pins[]` create one group per pin for single-pin functions. `madera_mux_funcs[]` maps function names to group lists and hardware function values. `struct madera_pin_private` stores parent `struct madera`, selected `madera_pin_chip`, device, and pinctrl device. Core callback sets are `madera_pin_group_ops`, `madera_pin_mux_ops`, `madera_pin_conf_ops`, and `madera_pin_desc`.

## Control Flow
Probe gets the parent Madera device, inherits its fwnode, allocates private data, selects the chip descriptor based on `madera->type` and enabled config symbols, sets the pin count, registers and initializes pinctrl, optionally registers platform-data mappings, enables pinctrl, and stores driver data. Group callbacks combine chip-specific alternate-function groups with generated single-pin groups. Mux selection writes alt-function groups by clearing function bits for all group pins or writes a function value for one GPIO pin. Pinconf get/set reads or updates two GPIO control registers per pin.

## Dependencies
The file depends on Madera MFD core/register headers, regmap, platform devices, firmware property helpers, pinctrl core, generic pinconf, and the chip descriptors declared in `pinctrl-madera.h`. The Makefile controls which chip descriptor objects are linked.

## Integration Points
The parent MFD creates a `madera-pinctrl` platform device and supplies type, regmap, fwnode, and optional platform-data GPIO mappings. Chip-specific files in the listed set provide `madera_pin_chip` descriptors. Device-tree consumers use generic pinctrl mappings, and GPIO consumers interact through pinmux GPIO request/direction callbacks rather than a local gpiochip in this file.

## Risks
Probe returns `-ENODEV` if the parent type has no enabled descriptor object. The static 40-pin table must cover every chip descriptor's `n_pins`. Mux selector behavior differs for alternate functions (`func == 0`) versus single-pin functions, so group indexes must be interpreted carefully. Drive strength accepts only 4 mA and 8 mA; invalid values warn and encode as 0. Some pinconf paths use different control registers for direction/level, making register mask mistakes subtle.

## Test/Build Signals
Build with `CONFIG_PINCTRL_MADERA` and each chip-specific boolean should validate link coverage. Runtime signals include successful `madera-pinctrl` probe for each supported Madera type, correct group count of chip groups plus `n_pins`, mux tests for one alternate group and one single-pin function, and pinconf get/set tests for bias, drive mode, drive strength, debounce, input, Schmitt, and output level.
