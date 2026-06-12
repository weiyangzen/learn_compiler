# Research: sources/linux/drivers/gpio/gpio-tps6586x.c

## Purpose
This driver exposes four GPIO-capable pins on the TI TPS6586x PMIC as output-focused GPIOs with IRQ mapping to parent PMIC interrupt lines.

## Important APIs/Data Structures
`struct tps6586x_gpio` stores a gpiochip and parent device pointer. Register constants `TPS6586X_GPIOSET1` and `TPS6586X_GPIOSET2` hold mode and output state. The gpiochip defines output direction, set, get, and to_irq.

## Control Flow
Probe mirrors the parent firmware node to the child device, gets optional platform data for fixed GPIO base, fills the gpiochip, and registers it. `tps6586x_gpio_output()` sets the initial value in `GPIOSET2`, then writes a two-bit mode field in `GPIOSET1` to configure output. `to_irq()` maps offsets to parent virtual IRQs starting at `TPS6586X_INT_PLDO_0`.

## Dependencies
It depends on the TPS6586x MFD API, platform data or OF node inheritance, gpiolib, and parent IRQ mapping.

## Integration Points
The driver is registered during `subsys_initcall` as platform driver `tps6586x-gpio`. It is a child of the TPS6586x MFD.

## Risks
The source explicitly notes missing handling for dedicated input mode. There is no direction_input callback or get_direction callback. GPIO base may be fixed by legacy platform data, otherwise dynamic.

## Test/Build Signals
Build requires `linux/mfd/tps6586x.h`. Runtime validation should cover output mode programming, readback from `GPIOSET2`, parent IRQ mapping for all four lines, and platform-data versus firmware-node registration paths.
