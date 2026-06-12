# Research: sources/linux/drivers/gpio/gpio-tps65218.c

## Purpose
This driver exposes the three GPO lines on the TI TPS65218 PMIC. It handles protected register writes and validates electrical mode constraints for open-drain and push-pull operation.

## Important APIs/Data Structures
`struct tps65218_gpio` stores the parent PMIC pointer and gpiochip. The template chip defines request, output direction, get, set, and set_config. Register access uses TPS65218 helper functions with `TPS65218_PROTECT_L1`.

## Control Flow
Probe gets parent driver data, allocates private state, copies the template chip, and registers the gpiochip. `tps65218_gpio_request()` validates line electrical flags: GPO1 and GPO3 must be open-drain, GPO2 can be push-pull or open-drain, and open-source is rejected. Request also disables sequencer ownership or reset functions before exposing the line. Set/get operate through `TPS65218_REG_ENABLE2`; set_config adjusts GPO2 buffer mode or acknowledges hardwired open-drain lines.

## Dependencies
It depends on the TPS65218 MFD API, regmap, pinconf flags exposed by gpiolib, platform matching, and sleepable GPIO behavior.

## Integration Points
It binds to OF compatible `ti,tps65218-gpio` or platform ID `tps65218-gpio`. Consumers must request lines with proper open-drain flags where required.

## Risks
The request path performs hardware reconfiguration and may fail after partial changes if a later protected write fails. It only supports output direction; no input callback is provided. Consumer electrical flags are critical for safe use.

## Test/Build Signals
Build requires the TPS65218 MFD header. Runtime validation should cover each offset's request constraints, protected register write failures, GPO2 drive mode switching, and output readback from `ENABLE2`.
