# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm6368.c

## Purpose
This file implements BCM6368-specific pinctrl and pinmux support on the shared BCM63xx framework. It models 38 GPIOs, per-pin mode bits, and an overlay/base-mode field used for functions such as UART1.

## Important APIs/Data Structures
`struct bcm6368_function` records function name, groups, base-mode selector, and output-direction bitmap. `struct bcm6368_priv` owns a `regmap_field *overlays` for the base-mode register. Pin descriptors can mark pins that participate in base-mode overlays through `drv_data`. `bcm6368_groups`, `bcm6368_funcs`, and `bcm6368_soc` define the public pinctrl layout.

## Control Flow
`bcm6368_pinctrl_probe()` allocates private data, delegates common registration to `bcm63xx_pinctrl_probe()`, and then allocates the base-mode regmap field. `bcm6368_pinctrl_set_mux()` either clears mode bits for all pins in a base-mode group and writes the overlay selector, or switches an individual pin into mux mode after returning overlays to GPIO. It then updates GPIO directions through the registered gpiochip range based on the function's direction bitmap. GPIO request enable clears the pin's mode bit and, if needed, returns overlays to GPIO.

## Dependencies
The file depends on the common BCM63xx syscon/regmap probe, `regmap_field_write()`, generic pinconf DT mapping, and gpiolib direction callbacks found through pinctrl GPIO ranges. `.strict = true` asks the pinmux core to enforce GPIO versus mux ownership.

## Integration Points
The OF compatible is `brcm,bcm6368-pinctrl`. It integrates with the common BCM63xx GPIO child path and with pinctrl consumers through per-pin GPIO groups plus multi-pin overlay groups. Direction updates bridge pinmux state into gpiolib where the GPIO chip is available.

## Risks
Base-mode and per-pin mode bits interact: selecting a base-mode function clears normal mode bits, while selecting an ordinary function may force the overlay field back to GPIO. Direction bitmap indexing must match the group pin order. The overlay field is allocated after common pinctrl registration, so failures after registration must rely on devm cleanup paths.

## Test/Build Signals
The file registers with `builtin_platform_driver(bcm6368_pinctrl_driver)`. Build signals include shared BCM63xx and regmap-field compatibility. Runtime signals include probe on `brcm,bcm6368-pinctrl`, successful overlay field allocation, UART/base-mode selection, and GPIO reclaim of overlay-capable pins.
