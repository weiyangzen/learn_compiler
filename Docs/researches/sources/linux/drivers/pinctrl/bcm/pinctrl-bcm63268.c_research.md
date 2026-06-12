# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm63268.c

## Purpose
This file implements BCM63268-specific pinctrl and pinmux support on top of the shared BCM63xx framework. It handles 52 GPIOs, LED muxing, Wi-Fi/control muxing, and broad base-mode selections such as NAND, DECT, and VDSL PHY functions.

## Important APIs/Data Structures
`enum bcm63268_pinctrl_reg` selects which hardware register a function writes: LED control, mode, control, or base mode. `struct bcm63268_function` records function metadata plus target register and mask. `bcm63268_pins` carries optional base-mode masks in `drv_data`, while `bcm63268_groups` and `bcm63268_funcs` describe individual GPIO groups and multi-pin base-mode groups. `bcm63268_soc` supplies the shared probe with pin and callback tables.

## Control Flow
The probe wrapper calls `bcm63xx_pinctrl_probe()`. Before selecting any mux, `bcm63268_pinctrl_set_mux()` iterates over all pins in the selected group and calls `bcm63268_set_gpio()` to clear conflicting base modes, mode bits, LED bits, or control bits. It then writes the selected function's target register and mask. GPIO requests use the same `bcm63268_set_gpio()` path to force a line back to GPIO mode.

## Dependencies
The driver depends on the common BCM63xx regmap/syscon probe and gpiolib registration. Register writes use `regmap_update_bits()` into SoC GPIO/pinmux registers. Generic pinconf DT mapping is reused for pin nodes, and `.strict = true` enforces pinmux/GPIO exclusivity through the pinmux core.

## Integration Points
The OF compatible is `brcm,bcm63268-pinctrl`. The file's groups expose LED, serial LED, NAND, DECT, VDSL, Wi-Fi/control, and GPIO functions to pinctrl consumers. GPIO child nodes matching BCM63xx compatibles are discovered by the common helper under the parent syscon.

## Risks
Base-mode groups cover multiple pins and can overlap with individual GPIO/LED/control functions; missing a cleanup bit in `bcm63268_set_gpio()` can leave a hidden mux active. Pins above bank 0 use bank-relative masks for `CTRL_REG`, so off-by-bank errors would affect the wrong line. The function table drives multiple register formats through one switch, making table `reg` and `mask` accuracy critical.

## Test/Build Signals
The file registers through `builtin_platform_driver(bcm63268_pinctrl_driver)`. Build coverage should validate the shared BCM63xx interfaces and enum switch. Runtime signals include successful probe on `brcm,bcm63268-pinctrl`, correct GPIO fallback for LED and Wi-Fi-capable pins, and correct activation/deactivation of multi-pin base modes such as NAND.
