# Research: sources/linux/drivers/gpio/gpio-tps65086.c

## Purpose
This platform child driver exposes four output-only GPOs on the TI TPS65086 PMIC through the parent MFD regmap.

## Important APIs/Data Structures
`struct tps65086_gpio` contains a gpiochip and parent `struct tps65086`. The template gpiochip provides `get_direction`, `direction_input`, `direction_output`, `get`, and `set` callbacks. All lines are encoded in bits 4 through 7 of `TPS65086_GPOCTRL`.

## Control Flow
Probe gets the parent MFD driver data, copies the template chip, sets the parent device, and registers the gpiochip. Direction output and set both update the relevant `TPS65086_GPOCTRL` bit; get reads the same register and returns the bit state. Direction input always fails with `-EINVAL`.

## Dependencies
It depends on the TPS65086 MFD, regmap, platform device IDs, and gpiolib.

## Integration Points
The driver binds to platform ID `tps65086-gpio` created by the MFD core. It exposes PMIC GPOs as sleepable GPIO lines.

## Risks
All lines are output-only, so consumers expecting bidirectional GPIOs will fail. The probe stores the gpiochip parent as `gpio->tps->dev`, while registration is managed under `pdev->dev`; this is intentional but can affect logging and firmware-node expectations.

## Test/Build Signals
Build requires `linux/mfd/tps65086.h`, regmap, and gpiolib. Runtime tests should verify writes to bits 4-7, readback, input-direction failure, and MFD child creation.
