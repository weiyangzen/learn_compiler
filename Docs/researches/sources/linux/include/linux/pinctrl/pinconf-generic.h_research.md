# Research: sources/linux/include/linux/pinctrl/pinconf-generic.h

## Purpose
Defines the generic pin configuration vocabulary used by pinctrl drivers and Device Tree parsers. It standardizes bias, drive, input, output, sleep, skew, slew, and power-source configuration parameters.

## Important APIs/Data Structures
`enum pin_config_param` is the central ABI for packed pin configuration values. `PIN_CONF_PACKED()`, `pinconf_to_config_param()`, `pinconf_to_config_argument()`, and `pinconf_to_config_packed()` encode a parameter in the low 8 bits and a 24-bit argument above it. `struct pin_config_item` describes debug formatting, while `struct pinconf_generic_params` maps firmware properties to generic parameters and defaults.

## Control Flow
Drivers or firmware parsers build packed `unsigned long` configs, then pinconf operations unpack the parameter and argument. The inline helpers for group, pin, and all parsing delegate to `pinconf_generic_dt_node_to_map()` with different `enum pinctrl_map_type` values.

## Dependencies
Includes `linux/types.h` and `linux/pinctrl/machine.h`; forward-declares `device_node`, `pinctrl_dev`, and `pinctrl_map`.

## Integration Points
Used by generic pinconf-capable pinctrl drivers, Device Tree map construction, debugfs display, and custom parameter support advertised through `struct pinctrl_desc`.

## Risks
Arguments are limited to 24 bits, so larger values cannot be represented in the packed format. `PIN_CONFIG_END + 1` is reserved for custom parameters, so drivers must avoid collisions with generic enum values.

## Test/Build Signals
Build coverage depends on pinctrl and generic pinconf users compiling their DT parsers. Useful checks include verifying packed/unpacked round trips and DT nodes that exercise group, pin, and inferred map types.
