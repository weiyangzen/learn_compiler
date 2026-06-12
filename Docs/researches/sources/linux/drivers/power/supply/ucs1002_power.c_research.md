# Research: sources/linux/drivers/power/supply/ucs1002_power.c

## Purpose
This I2C driver supports the Microchip UCS1002 programmable USB port power controller, exposing USB power delivery properties and a VBUS regulator.

## Important APIs and Data Structures
- `struct ucs1002_info` stores the power supply, I2C client, regmap, copied regulator descriptor, regulator device, presence flag, output-disable flag, delayed health work, and health state.
- `ucs1002_charger_desc` exposes `ONLINE`, accumulated charge, current, max current, portable-device presence, manufacturer, USB type, and health.
- `ucs1002_regulator_descriptor` exposes a fixed 5 V `ucs1002-vbus` regulator controlled through `UCS1002_REG_SWITCH_CFG`.
- Current and charge helpers convert bit-weighted hardware registers to microamp and microamp-hour values.

## Control Flow
Probe creates an I2C regmap, gets named DT IRQs, validates the product ID, enables charge rationing, configures default BC1.2 CDP mode with pin override, sets a safe 500 mA current limit, registers the power supply, reads pin status to decide regulator enable polarity, registers the VBUS regulator, initializes health, and requests optional attach-detect and alert IRQs. Property reads use regmap-backed helpers. Writes can change current limit or USB type. Attach IRQ updates `present` and emits power-supply changes; alert IRQ schedules immediate health polling, which reads interrupt status and updates the `health` sysfs attribute.

## Dependencies
The driver depends on I2C, regmap, OF named IRQs, power-supply core, regulator core/regmap helpers, delayed work, and standard USB type enums.

## Integration Points
It binds to OF compatible `microchip,ucs1002`. It integrates with userspace through `/sys/class/power_supply/ucs1002` and with regulator consumers through `ucs1002-vbus`. Named interrupts are `a_det` and `alert`.

## Risks
`ucs1002_get_max_current()` indexes `ucs1002_current_limit_uA` with `reg & GENMASK(3, 0)` although the table has eight entries; unexpected high register values can index out of bounds. Setting current to zero disables output through regulator state but later re-enable depends on regulator use count and nonzero current. Health polling reschedules only for persistent error status and otherwise just notifies the `health` attribute.

## Test and Build Signals
Build requires regmap-I2C, regulator, OF IRQ, and power-supply APIs. Runtime tests should validate product-ID rejection, current-limit table writes and readback, USB type mapping, attach-detect IRQ uevents, alert-to-health transitions, regulator enable polarity, and the zero-current output-disable path.
