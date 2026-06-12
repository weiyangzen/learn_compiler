# Research: sources/linux/include/linux/regulator/gpio-regulator.h

## Purpose
This header defines platform configuration for regulators whose output voltage or current is selected by GPIO states.

## Important APIs/Data Structures
`struct gpio_regulator_state` maps a value in microvolts or microamps to a GPIO bitfield. `struct gpio_regulator_config` stores supply names, boot state, startup delay, GPIO flags/count, state table, regulator type, and init data.

## Control Flow
There are no functions. The GPIO regulator driver reads the configuration, requests GPIOs with the provided flags, matches consumer requests to state table entries, and drives GPIOs to the encoded state.

## Dependencies
The header includes `linux/gpio/consumer.h`, forward-declares `struct regulator_init_data`, and references `enum regulator_type`.

## Integration Points
It integrates GPIO descriptor management with the regulator framework for simple board-controlled voltage/current selectors.

## Risks
State table bitfields must align with GPIO ordering. Wrong `regulator_type` or values can expose voltage states as current states or vice versa. Boot state and GPIO flags affect initial rail behavior.

## Test/Build Signals
Build signals include GPIO regulator driver compilation. Runtime signals include GPIO request/configuration, state transition correctness, and regulator constraint matching.
