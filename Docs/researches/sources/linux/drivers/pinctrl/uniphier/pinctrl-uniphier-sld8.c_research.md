# Research: sources/linux/drivers/pinctrl/uniphier/pinctrl-uniphier-sld8.c

## Purpose
This file provides the UniPhier SLD8 SoC pinctrl description. It is responsible for declaring SLD8 pins, named mux groups, pinmux functions, GPIO ranges, a GPIO mux policy, and the platform-driver glue for the generic UniPhier pinctrl implementation.

## Important APIs/Data Structures
`uniphier_sld8_pins` defines the pin descriptors and their packed electrical attributes. The group data includes eMMC, Ethernet MII/RMII, I2C, NAND, SD, SPI, system bus chip-select variants, UART variants, USB, and GPIO groups. The file uses `UNIPHIER_PINCTRL_GROUP` for muxed groups and `UNIPHIER_PINCTRL_GROUP_GPIO` where mux values are not supplied. `uniphier_sld8_functions` maps function names to group-name arrays. `uniphier_sld8_pindata` is the exported SoC data object passed to the common probe helper.

## Control Flow
The platform driver is registered by `builtin_platform_driver`. When a device-tree node matches `socionext,uniphier-sld8-pinctrl`, `uniphier_sld8_pinctrl_probe()` calls `uniphier_pinctrl_probe()`. GPIO mux selection runs through `uniphier_sld8_get_gpio_muxval()`, which returns `0` for XIRQ0-XIRQ7 offsets `120..127`, `14` for selected higher XIRQ offsets, and `15` otherwise.

## Dependencies
The file depends on common Linux platform, OF, and pinctrl headers and the local `pinctrl-uniphier.h` definitions. Register-level behavior is delegated to the shared UniPhier pinctrl core.

## Integration Points
The driver name is `uniphier-sld8-pinctrl`, and the compatible string is `socionext,uniphier-sld8-pinctrl`. `.caps = 0` means the SLD8 table uses the common default behavior without the Pro5 debug mux or PXS3 per-pin input-enable flags.

## Risks
SLD8 has several overlapping mux choices, such as I2C2/I2C3 on the same pins and UART/USB overlap. The static tables must match the intended board usage, and the GPIO/XIRQ switch statement must remain consistent with GPIO numbering.

## Test/Build Signals
Successful compilation checks macro usage and group array lengths. Runtime signals include successful DT probe, pinctrl registration, and board-level validation of multiplexed buses, especially overlapping UART/USB/I2C selections and XIRQ GPIO behavior.
