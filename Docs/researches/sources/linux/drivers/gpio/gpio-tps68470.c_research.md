# Research: sources/linux/drivers/gpio/gpio-tps68470.c

## Purpose
This driver exposes GPIO and logic-output pins on the Intel-used TPS68470 PMIC. It models seven regular GPIOs plus three always-output signal GPOs.

## Important APIs/Data Structures
`struct tps68470_gpio_data` stores the parent regmap and gpiochip. Constants split the namespace into `TPS68470_N_REGULAR_GPIO`, `TPS68470_N_LOGIC_OUTPUT`, and total GPIO count. Named lines include `gpio.0` through `gpio.6`, `s_enable`, `s_idle`, and `s_resetn`.

## Control Flow
Probe allocates state, gets the parent regmap from driver data, fills gpiochip callbacks and names, registers it, then optionally enables I2C daisy-chain mode by forcing GPIO1 and GPIO2 to input when `daisy-chain-enable` is present. Regular GPIO direction is controlled through per-line `TPS68470_GPIO_CTL_REG_A(offset)` mode bits. Output state uses `TPS68470_REG_GPDO` for regular GPIOs and `TPS68470_REG_SGPO` for logic outputs.

## Dependencies
It depends on the TPS68470 MFD header, regmap, platform devices, device properties, and gpiolib.

## Integration Points
The platform alias is `tps68470-gpio`. The parent PMIC driver provides the regmap. Consumers see the signal outputs as GPIO offsets after the regular GPIO range.

## Risks
Logic outputs are always output-only and reject input direction. Error logging in `tps68470_gpio_get()` prints `TPS68470_REG_SGPO` even when the failed register is `GPDO`. Daisy-chain property handling changes two lines after gpiochip registration, which can surprise early consumers if ordering changes.

## Test/Build Signals
Build requires TPS68470 MFD definitions and regmap. Runtime checks should cover regular direction modes, logic-output get/set, named lines, and the `daisy-chain-enable` property path.
