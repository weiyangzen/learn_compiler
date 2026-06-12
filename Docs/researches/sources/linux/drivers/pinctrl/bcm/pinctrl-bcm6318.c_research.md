# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm6318.c

## Purpose
This file provides the BCM6318-specific pinctrl/pinmux tables and register programming callbacks for the shared BCM63xx pinctrl framework. It covers 50 GPIOs with mode, mux, and pad registers for SoC alternate functions.

## Important APIs/Data Structures
`struct bcm6318_function` records function name, supported groups, mode value, and mux value. Static `bcm6318_pins`, per-pin group arrays, `bcm6318_groups`, and `bcm6318_funcs` define the pinctrl topology. `bcm6318_soc` binds the SoC data to shared `bcm63xx_pinctrl_probe()`. Helpers `bcm6318_mux_off()` and `bcm6318_pad_off()` map pins to packed two-bit mux and four-bit pad register fields.

## Control Flow
Probe is a thin wrapper around `bcm63xx_pinctrl_probe()`. Pinctrl queries return data from the static group/function arrays. `bcm6318_pinctrl_set_mux()` programs the first pin of the requested group with `bcm6318_rmw_mux()`. GPIO requests call `bcm6318_gpio_request_enable()`, which disables alternate functions differently for pins 0-12 and 13-41; the latter range uses mux value 3 as GPIO and clears pad configuration.

## Dependencies
The file depends on `pinctrl-bcm63xx.h` for shared state, `BCM_PIN_GROUP`, and the common probe contract. It uses regmap updates against the parent syscon supplied by the common driver. It also depends on generic pinconf DT mapping through `pinconf_generic_dt_node_to_map_pin`.

## Integration Points
The OF compatible is `brcm,bcm6318-pinctrl`, and GPIO child registration is delegated to the common BCM63xx code when a matching GPIO child node is present. It integrates with pinmux consumers through named function/group selections and with gpiolib through `.gpio_request_enable`.

## Risks
The split GPIO rules are easy to regress: pins 0-12 and 13-41 require different mux values, while pins beyond those ranges receive no explicit disable path. Packed mux/pad offsets must match hardware layout exactly because each write touches a shared register field. Like other BCM63xx drivers, the set-mux path assumes the first group pin is sufficient for function selection except where group data encodes broader behavior.

## Test/Build Signals
The driver is registered with `builtin_platform_driver(bcm6318_pinctrl_driver)`. Build signals include successful compilation against the shared BCM63xx header and pinctrl ops. Runtime signals include probe on `brcm,bcm6318-pinctrl`, GPIO child registration through the shared code, and correct GPIO fallback for both low and mid pin ranges.
