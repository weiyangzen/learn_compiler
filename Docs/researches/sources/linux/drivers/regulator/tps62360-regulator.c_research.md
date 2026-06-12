# Research: sources/linux/drivers/regulator/tps62360-regulator.c

## Purpose
This file implements an I2C regulator driver for TI TPS62360, TPS62361, TPS62362, and TPS62363 buck regulators. It provides voltage selection, PWM/normal mode switching, optional GPIO-based VSET bank selection, internal pulldown setup, and shutdown output-discharge handling.

## Important APIs and Data Structures
- `struct tps62360_chip` stores descriptor, regmap, optional `vsel0`/`vsel1` GPIOs, voltage mask, VSET LRU state, and board feature flags.
- `find_voltage_set_register()` manages four VSET registers with an LRU policy when GPIO bank selection is available.
- `tps62360_dcdc_ops` provides custom selector and mode callbacks plus linear voltage listing and voltage-time calculation.
- OF/platform data carries default GPIO states and booleans for internal pulldown and output discharge.

## Control Flow
`tps62360_probe()` identifies the chip from OF match data or I2C ID, obtains platform data or parses OF, sets voltage range metadata based on chip family, initializes I2C regmap, derives the initial VSET bank from default GPIO states, optionally acquires both VSEL GPIOs, initializes VSET LRU state, programs control/ramp settings through `tps62360_init_dcdc()`, and registers the regulator.

On voltage changes, `tps62360_dcdc_set_voltage_sel()` either updates the current VSET register directly or uses the LRU cache to reuse or replace a VSET bank, then drives GPIOs to select that bank. Mode changes set or clear `FORCE_PWM_ENABLE` in either the active VSET register or all VSET registers when GPIO bank switching is active.

Shutdown enables the output discharge path if the board requested `en_discharge`.

## Dependencies
- I2C, regmap, GPIO descriptors, OF matching, and regulator core.
- Platform data definitions from `linux/regulator/tps62360.h`.
- Optional `vsel0` and `vsel1` GPIOs for fast bank selection.

## Integration Points
- I2C IDs and OF compatibles cover `tps62360` through `tps62363`.
- Regulator consumers see one voltage regulator whose range differs by chip variant.
- GPIO state in board data or OF controls initial VSET bank selection and must match hardware strap expectations.

## Risks
- The LRU cache mirrors hardware VSET contents; missed writes or GPIO errors can desynchronize software from the selected bank.
- Mode writes must update all VSET banks when GPIOs are valid, otherwise later bank switches can silently change PWM mode.
- `tps62360_shutdown()` only applies discharge on system shutdown, not normal regulator disable.
- The probe error message for failed regulator registration references `id->name`, which may be unsafe if probing came only from OF and no I2C ID was available.

## Test and Build Signals
- Build with I2C, GPIO, OF, regmap, and regulator support.
- Probe tests should cover each chip variant and both GPIO-present and GPIO-absent configurations.
- Runtime tests should switch voltage selectors enough times to exercise VSET reuse and LRU replacement.
- Shutdown testing should confirm output discharge bit behavior when `ti,enable-vout-discharge` is set.
