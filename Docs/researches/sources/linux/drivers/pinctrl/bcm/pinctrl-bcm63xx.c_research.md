# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm63xx.c

## Purpose
This file is the shared BCM63xx pinctrl/GPIO core used by the SoC-specific BCM6318, BCM6328, BCM6358, BCM6362, BCM6368, and BCM63268 drivers. It centralizes syscon regmap acquisition, pinctrl registration, and optional GPIO registration via gpio-regmap.

## Important APIs/Data Structures
`bcm63xx_reg_mask_xlate()` translates a GPIO line into a register offset and bit mask for gpio-regmap, accounting for the hardware's reverse bank stride. `bcm63xx_gpio_of_match` lists compatible GPIO child nodes. `bcm63xx_gpio_probe()` builds `struct gpio_regmap_config`. `bcm63xx_pinctrl_probe()` is exported to SoC files and consumes `struct bcm63xx_pinctrl_soc`.

## Control Flow
The common probe allocates `struct bcm63xx_pinctrl`, stores private SoC data, obtains the parent's syscon regmap, builds a pinctrl descriptor from the SoC's pin and ops tables, and registers pinctrl. It then iterates over children of the parent OF node and registers a gpio-regmap chip for any BCM63xx GPIO-compatible child.

## Dependencies
The file depends on `linux/gpio/regmap.h`, `linux/mfd/syscon.h`, OF child iteration, and the shared declarations in `pinctrl-bcm63xx.h`. It expects the pinctrl device to be a child of a syscon-like parent whose OF node can be passed to `syscon_node_to_regmap()`.

## Integration Points
All listed BCM63xx SoC-specific pinctrl files call `bcm63xx_pinctrl_probe()`. GPIO integration is child-node based, with compatibles for the supported BCM63xx GPIO blocks. The registered pinctrl device carries SoC-specific callbacks while the GPIO chip uses common data, direction, and set registers.

## Risks
The gpio-regmap translator subtracts bank stride from the base register, so incorrect base constants or bank assumptions would address the wrong GPIO bank. The code searches children of the parent OF node rather than the pinctrl node, making DT hierarchy part of the contract. SoC-specific probe failures after common registration rely on devm resources for cleanup.

## Test/Build Signals
The exported symbol `bcm63xx_pinctrl_probe` must link with each SoC driver. Build signals include gpio-regmap and syscon API compatibility. Runtime signals include successful parent regmap lookup, pinctrl registration with the SoC descriptor, and GPIO chip registration for each matching child node.
