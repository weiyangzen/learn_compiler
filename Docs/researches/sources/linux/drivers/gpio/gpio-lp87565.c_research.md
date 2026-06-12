# Research: sources/linux/drivers/gpio/gpio-lp87565.c

## Purpose
This driver exposes three GPIO pins on TI LP87565-Q1 PMIC devices. It supports direction, value, pin mux request, and open-drain versus push-pull drive configuration through the parent regmap.

## Important APIs/Data Structures
`struct lp87565_gpio` stores the gpiochip and regmap pointer. The template chip defines request, get_direction, direction input/output, get, set, and set_config callbacks. Important registers come from `linux/mfd/lp87565.h`, including GPIO input/output/config and pin-function registers.

## Control Flow
Probe obtains parent LP87565 data, copies the gpiochip template, stores the parent regmap, and registers the gpiochip. Request programs each pin's function bit to GPIO mode. Direction output sets the output value first, then sets the direction bit; direction input clears the direction bit.

## Dependencies
It depends on `linux/mfd/lp87565.h`, regmap, platform device IDs, and gpiolib pinconf constants.

## Integration Points
The platform device ID is `lp87565-q1-gpio`. The driver integrates with the MFD parent and uses shared PMIC registers for mux, direction, value, and drive mode.

## Risks
Drive mode bit calculation uses `offset + __ffs(LP87565_GPIO1_OD)`, so register layout must keep GPIO OD bits contiguous. Request must be called before use to ensure pins are in GPIO mode. Regmap errors from direction/value operations are returned to consumers.

## Test/Build Signals
Build signals are the platform ID table and MFD header dependency. Runtime tests should cover three pin-function mux writes, input/output direction transitions, input register reads, output register writes, and both supported pinconf drive modes.
