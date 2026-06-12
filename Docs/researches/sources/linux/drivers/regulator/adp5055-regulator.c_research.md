# Research: sources/linux/drivers/regulator/adp5055-regulator.c

## Purpose

`adp5055-regulator.c` implements an I2C regulator driver for the Analog Devices ADP5055 triple buck regulator. It registers three voltage regulators, programs DVS limits, enable mode, fast-transient settings, power-good masking, active discharge, ramp delay, and pulse-skipping mode.

## Important APIs and Data Structures

- `struct adp5055` stores the device, regmap, `tset`, optional enable GPIOs, software-enable mode, per-channel DVS limits, fast-transient settings, and power-good masks.
- Register and mask definitions cover `CTRL123`, mode registers, delay registers, VID registers, DVS limit registers, fast-transient config, and power-good config.
- `adp5055_voltage_ranges[]` maps 8-bit VID selectors from 408 mV in 1.5 mV steps.
- `adp5055_of_parse_cb()` is a per-regulator parser for optional enable GPIOs and ADI-specific regulator properties.
- `adp5055_ops` uses regulator regmap helpers plus custom normal/idle mode callbacks.
- `adp5055_regulators[]` defines `buck0`, `buck1`, and `buck2`.

## Control Flow

Probe requires regulator init data from the device OF node, allocates state, sets defaults, initializes the I2C regmap, then loops over the three buck descriptors. For each channel it selects a ramp delay table based on `tset`, prepares a regulator config, and registers the regulator. After registration, `adp5055_parse_fw()` writes global and per-channel firmware-derived settings to the PMIC.

During descriptor parsing, `adp5055_of_parse_cb()` acquires an optional `enable` GPIO or marks software enable mode, reads DVS upper/lower limits with defaults, validates their ranges, parses `adi,fast-transient`, and records `adi,mask-power-good`.

Mode set/get operate on per-channel PSM bits in `ADP5055_CTRL_MODE2`, mapping normal to PSM clear and idle to PSM set. Firmware parsing writes DVS limit registers, enable mode, OCP blanking, fast-transient config, and power-good config.

## Dependencies

- I2C and regmap support for 8-bit ADP5055 registers.
- Device-tree compatible `adi,adp5055` and regulator child properties.
- Optional GPIO descriptors named `enable`.
- Regulator framework support for active discharge and ramp-delay regmap helpers.

## Integration Points

- Registers as I2C driver `adp5055`.
- Exposes three regulator names, `buck0` through `buck2`, matched directly from OF.
- Uses firmware properties `adi,tset-us`, `adi,ocp-blanking`, `adi,delay-power-good`, `adi,dvs-limit-*`, `adi,fast-transient`, and `adi,mask-power-good`.
- Integrates hardware enable GPIOs through `config.ena_gpiod`.

## Risks

- The source as listed contains a duplicated local declaration of `struct adp5055 *adp5055` in `adp5055_set_mode()`, which is a compile-time error unless corrected elsewhere.
- `tset` is parsed in `adp5055_parse_fw()` after regulators are registered, but ramp-delay table selection occurs before that parse, so a DT `adi,tset-us` override may not influence the selected ramp table.
- The code passes non-error positive DVS limit values to `dev_err_probe()` as error codes on validation failure, which can produce unusual return values.
- `of_get_regulator_init_data()` is called only for `adp5055_regulators[0]`, then reused for all regulators.
- `adi,fast-transient` parsing loops through possible values using `of_property_match_string()` in a way that may not distinguish missing property from unsupported string as clearly as intended.

## Test and Build Signals

- Built as the `adp5055` I2C regulator driver.
- Immediate build signal should catch the duplicated declaration in `adp5055_set_mode()`.
- Runtime validation should cover all three bucks, GPIO and software enable modes, DVS limit boundaries, `tset` values 2600 and 20800 us, normal/idle mode toggling, active discharge, ramp delay programming, and all fast-transient property values.
