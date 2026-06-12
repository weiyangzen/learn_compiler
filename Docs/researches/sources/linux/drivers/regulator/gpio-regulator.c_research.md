# Research: sources/linux/drivers/regulator/gpio-regulator.c

## Purpose

`gpio-regulator.c` implements a platform regulator whose voltage or current limit is selected by driving one or more GPIOs to predeclared bit patterns. It supports DT/platform-data state tables, optional input supply, optional enable GPIO, boot-state initialization, and voltage or current regulator types.

## Important APIs and Data Structures

- `struct gpio_regulator_data` stores the descriptor, GPIO descriptor array, state table, and current GPIO bitfield state.
- `gpio_regulator_get_value()` maps the current GPIO bitfield back to a configured voltage/current value.
- `gpio_regulator_set_voltage()` selects the lowest configured voltage within the requested range.
- `gpio_regulator_set_current_limit()` selects the highest configured current within the requested range.
- `gpio_regulator_voltage_ops` and `gpio_regulator_current_ops` expose the type-specific regulator operations.
- `of_get_gpio_regulator_config()` parses DT constraints, GPIO init states, value/state table, regulator type, delays, and input supply.

## Control Flow

Probe allocates driver data, obtains configuration from platform data or DT, duplicates the supply name, allocates GPIO descriptor storage, optionally records input supply, gets each selector GPIO with its initial output flag, duplicates the state table, selects descriptor type and ops, computes initial state from GPIO flags, obtains an optional nonexclusive `enable` GPIO, registers the regulator, and stores platform driver data.

Voltage setting scans the configured states for the smallest value within `[min_uV, max_uV]`, writes each selector GPIO according to the target bitfield, updates cached state, and optionally returns the state index as selector. Current-limit setting scans for the largest value within `[min_uA, max_uA]` and writes selector GPIOs similarly. Listing voltage returns the configured state value by selector index.

## Dependencies

- Platform device, regulator core, regulator machine and OF helpers, GPIO consumer API, OF properties, and platform data from `linux/regulator/gpio-regulator.h`.
- DT compatible `regulator-gpio`.
- DT properties include `states`, optional `gpios-states`, `regulator-type`, `startup-delay-us`, `vin-supply`, and legacy `enable-at-boot`.

## Integration Points

- Platform driver name and alias `gpio-regulator`, registered with `subsys_initcall()`.
- Regulator core owns the optional enable GPIO after registration.
- Selector GPIO consumer names are set to the regulator name for diagnostics.
- Supports either `REGULATOR_VOLTAGE` or `REGULATOR_CURRENT` based on configuration.

## Risks

- Probe does not explicitly check `config` for NULL in the non-DT path before dereferencing; platform-data users must provide valid config.
- `states` property length is divided by two without checking odd element counts, so malformed DT may silently ignore the last value.
- Initial cached state is inferred from output flags, not read back from GPIO hardware.
- Voltage and current selection use different policies: lowest matching voltage versus highest matching current.
- Selector GPIOs are driven sequentially, so intermediate invalid states may appear briefly on hardware.

## Test and Build Signals

- Build with GPIO consumer, OF, platform device, and regulator support.
- DT tests should validate state parsing, GPIO initial states, voltage/current type selection, input supply, and legacy boot property.
- Runtime tests should cover value lookup, voltage/current range matching, no-match errors, selector listing bounds, and enable GPIO behavior.
- Hardware tests should watch selector GPIO transitions for devices sensitive to intermediate states.
