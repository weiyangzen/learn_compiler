# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-pxs3.c

## Purpose
This file describes pin control for the UniPhier PXS3 SoC. It provides static pin metadata, mux groups, functions, GPIO mux handling, and capability flags to the shared UniPhier pinctrl driver.

## Important APIs/Data Structures
`uniphier_pxs3_pins` is the primary pin descriptor table. PXS3 uses many `UNIPHIER_PIN_IECTRL_EXIST` entries, 3-bit and 2-bit drive-strength types, and pull-up/down attributes packed by `UNIPHIER_PINCTRL_PIN`. Group arrays cover audio input/output, eMMC, Ethernet RGMII/RMII, I2C, NAND, SD, SPI, system bus, UART, USB, and GPIO-related groups. `uniphier_pxs3_functions` exposes the groups as pinmux functions. `uniphier_pxs3_pindata` binds the tables to `struct uniphier_pinctrl_socdata`.

## Control Flow
The built-in platform driver matches `socionext,uniphier-pxs3-pinctrl` and calls `uniphier_pxs3_pinctrl_probe()`. That probe function hands all SoC data to `uniphier_pinctrl_probe()`. GPIO mux selection uses `uniphier_pxs3_get_gpio_muxval()`: GPIO offsets `120..143` are XIRQ-related, pins `219..234` use mux value `0`, other XIRQ offsets use `14`, and all other GPIO requests use `15`.

## Dependencies
The file depends on Linux platform/OF/pinctrl infrastructure and on `pinctrl-uniphier.h`. The common UniPhier code provides the pinctrl/pinmux/pinconf operations and power-management hooks referenced through `uniphier_pinctrl_pm_ops`.

## Integration Points
The `.caps` field sets `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`, so the common driver should treat input-enable control as per-pin rather than absent or global. Device-tree consumers select groups/functions by the names declared in this file.

## Risks
PXS3 has a large and mixed attribute table, increasing the chance of wrong drive type, pull direction, or input-enable encoding. The XIRQ GPIO rule depends on both GPIO offset and physical pin number, so partial table edits can break interrupt-capable GPIO routing even if the driver still builds.

## Test/Build Signals
Compile-time group validation comes from the UniPhier group macro. Runtime validation requires a matching DT node, successful generic probe, and board-level tests for input-enable-sensitive pins, XIRQ GPIOs, Ethernet, storage, audio, and serial/USB mux selections.
