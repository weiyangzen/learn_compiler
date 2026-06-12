# Research: sources/linux/drivers/gpio/gpio-lp873x.c

## Purpose
This driver exposes the two GPO lines of TI LP873x PMICs. The lines are output-only and support open-drain versus push-pull configuration.

## Important APIs/Data Structures
`struct lp873x_gpio` stores the gpiochip and parent `struct lp873x`. Constants define four bits per GPO and the open-drain control bit. The template chip provides request, get_direction, direction_input/output, get, set, and set_config callbacks.

## Control Flow
Probe allocates state, gets parent driver data, copies the gpiochip template, points the chip parent at the LP873x device, and registers it. Request for offset 1 programs `CLKIN_PIN_SEL` to route the second pin as GPO2. Direction output and set update the output bit at `offset * BITS_PER_GPO`; direction input always fails.

## Dependencies
It depends on `linux/mfd/lp873x.h`, regmap, platform-device MFD children, and gpiolib.

## Integration Points
The platform device ID is `lp873x-gpio`. It is registered as an MFD child and uses the parent PMIC regmap. Pinconf drive mode maps to the GPO control open-drain bit.

## Risks
Only offset 0 and 1 are valid; request rejects other offsets though gpiolib should bounds-check. Offset 1 requires muxing away from CLKIN, so firmware/board design must not require that alternate function. It is output-only and returns `-EINVAL` for input direction.

## Test/Build Signals
Build signals are platform ID table and parent MFD headers. Runtime validation should cover both GPO offsets, CLKIN mux programming for GPO2, open-drain/push-pull pinconf, output reads/writes, and registration failure reporting.
