# Research: sources/linux/drivers/pinctrl/pinctrl-lantiq.c

## Purpose

This file provides the shared Lantiq pinctrl and pinmux core used by SoC-specific Lantiq drivers. It does not define a concrete platform driver itself; instead it supplies generic pinctrl ops, device-tree map parsing for Lantiq properties, mux validation helpers, GPIO request muxing, and the exported `ltq_pinctrl_register()` registration entry point.

## Important APIs/Data Structures

- `ltq_pinctrl_register()` is the exported integration API for platform drivers that populate `struct ltq_pinmux_info`.
- `ltq_pctrl_ops` exposes group count, name, pins, debug display, and custom DT map/free functions.
- `ltq_pmx_ops` exposes function count/name/groups, group mux programming, and GPIO request enable.
- `match_mfp()`, `match_mux()`, and `match_group_mux()` validate that requested group pins support the requested mux value before programming hardware.
- `ltq_pinctrl_dt_subnode_to_map()` translates `lantiq,pins`, `lantiq,groups`, `lantiq,function`, and SoC-provided pinconf properties into pinctrl maps.

## Control Flow

SoC code fills `struct ltq_pinmux_info` with pads, multifunction pin descriptors, groups, functions, pinconf property descriptors, and an `apply_mux()` callback. `ltq_pinctrl_register()` attaches this file's ops to the SoC descriptor and calls `devm_pinctrl_register()`. During DT parsing, each child node must specify either pins or groups, but not both; group mux maps are created when a function is present, and config maps are allocated for each matching pin or group after reading SoC-supported config properties. When a mux is requested, the code validates all pins in the group, resolves each pin's multifunction descriptor and mux index, then calls the SoC-specific `apply_mux()` callback.

## Dependencies

This file depends on `pinctrl-lantiq.h` for all shared structures and packing macros. It uses OF property APIs, pinctrl core types, pinmux APIs, `devm_pinctrl_register()`, and standard allocation helpers. Hardware-specific register access is deliberately delegated to the SoC `apply_mux()` callback.

## Integration Points

SoC-specific Lantiq platform drivers integrate by calling `ltq_pinctrl_register()` with a populated `ltq_pinmux_info`. Device tree integration is through Lantiq-specific properties rather than the fully generic pinconf DT mapper. GPIO integration is limited to muxing a pin to function value `0` when a GPIO is requested; actual GPIO controller behavior is outside this file.

## Risks

The DT map sizing logic allocates `2 * max_maps` entries based on the number of pins or groups, which assumes at most one mux and one config map per string. `kmemdup()` failures inside subnode parsing are not checked before the map pointer advances. `ltq_pmx_get_groups()` does not bounds-check `func`, relying on the pinctrl core to provide a valid selector. The code assumes function value `0` is GPIO in `ltq_pmx_gpio_request_enable()`.

## Test/Build Signals

Build signals are successful compilation of this helper with at least one SoC user that includes `pinctrl-lantiq.h`. Runtime signals include successful registration through `ltq_pinctrl_register()`, correct DT map creation for `lantiq,pins` and `lantiq,groups`, rejected nodes that specify both, and successful `apply_mux()` calls for valid groups. Error-path testing should cover unsupported mux values, missing MFP entries, and allocation failure in DT config maps.
