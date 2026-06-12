# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-pro5.c

## Purpose
This file provides the Socionext UniPhier Pro5-specific pin controller description. It is a data-heavy SoC binding layer: the generic UniPhier pinctrl core receives Pro5 pin descriptors, pin groups, pinmux functions, GPIO mux rules, and capability flags from this file.

## Important APIs/Data Structures
The central data structures are `uniphier_pro5_pins`, `uniphier_pro5_groups`, `uniphier_pro5_functions`, and `uniphier_pro5_pindata`. Pins are declared with `UNIPHIER_PINCTRL_PIN`, which embeds input-enable, drive-strength, pull-control, and pull-direction metadata in `pinctrl_pin_desc.drv_data`. Groups use static pin arrays and mux-value arrays, then are collected with `UNIPHIER_PINCTRL_GROUP`. Functions are exposed through `UNIPHIER_PINMUX_FUNCTION` and group-name arrays such as eMMC, Ethernet, I2C, NAND, PCIe, SD, SPI, system bus, UART, and USB groups.

## Control Flow
The platform driver's probe callback `uniphier_pro5_pinctrl_probe()` delegates directly to `uniphier_pinctrl_probe(pdev, &uniphier_pro5_pindata)`. The core then consumes the static pin/group/function tables. GPIO mux selection is routed through `uniphier_pro5_get_gpio_muxval()`, which returns mux value `14` for GPIO offsets `120..141` used by XIRQ pins and `15` for other GPIO requests.

## Dependencies
The file depends on Linux platform driver, OF match, and pinctrl headers, plus the local `pinctrl-uniphier.h` interface. The generic UniPhier implementation supplies `uniphier_pinctrl_probe()` and `uniphier_pinctrl_pm_ops`.

## Integration Points
Device-tree matching uses compatible string `socionext,uniphier-pro5-pinctrl`. Registration is built in through `builtin_platform_driver`. The SoC data sets `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`, which tells the common driver that Pro5 has separate debug mux handling.

## Risks
Most risk is in table correctness: pin numbers, mux values, and packed pin attributes must match hardware documentation. `UNIPHIER_PINCTRL_GROUP` catches pin/mux array length mismatches at build time, but it cannot validate semantic correctness. GPIO offsets for XIRQ handling are hard-coded and easy to regress if GPIO numbering changes.

## Test/Build Signals
The main build signal is successful compilation of this built-in driver with `pinctrl-uniphier.h`. Runtime confidence comes from probing a matching DT node, successful `uniphier_pinctrl_probe()`, and functional muxing for Pro5 peripherals and GPIO/XIRQ aliases.
