# Research: sources/linux/drivers/regulator/tps65132-regulator.c

## Purpose
This file implements an I2C regulator driver for the TI TPS65132 dual-output display bias supply. It exposes positive (`outp`) and negative (`outn`) outputs with voltage selection, optional enable GPIOs, and active-discharge support.

## Important APIs and Data Structures
- `struct tps65132_reg_pdata` stores optional enable GPIO, optional active-discharge GPIO, discharge duration, and cached enable state for each output.
- `struct tps65132_regulator` stores the device pointer and per-regulator GPIO data.
- `tps65132_regulator_ops` combines custom GPIO enable/disable/status with regmap-backed voltage selection and active-discharge control.
- `TPS65132_REGULATOR_DESC()` builds the two descriptors, including voltage range, vsel registers, active discharge register/mask, and OF names.
- `tps65132_regmap_config` excludes the sparse invalid register range between the discharge register and control register.

## Control Flow
Probe allocates driver data, initializes I2C regmap, stores client data, and registers both descriptors. During regulator registration, `tps65132_of_parse_cb()` attempts to acquire per-output `enable` and `active-discharge` GPIOs and reads `ti,active-discharge-time-us` when the discharge GPIO exists.

Enable drives the output's enable GPIO high when present and disables hardware active discharge if constraints request active-discharge disable, because hardware auto-enables the discharge bit on enable. Disable drives the enable GPIO low and, when an active-discharge GPIO exists, pulses it for the configured duration.

## Dependencies
- I2C, regmap, GPIO descriptors, regulator core, and OF regulator parsing.
- Device-tree child nodes named `outp` and `outn`.
- Optional GPIO properties for enable and active discharge.

## Integration Points
- I2C and OF compatible are `tps65132` / `ti,tps65132`.
- Both regulators use supply name `vin`.
- Active-discharge constraints from the regulator core affect enable-time register programming.

## Risks
- If no enable GPIO is present, `is_enabled()` always returns enabled because there is no status bit support.
- The active-discharge time property is required only when the discharge GPIO was successfully acquired.
- Enable GPIO errors other than probe deferral are ignored, so missing GPIOs silently fall back to always-enabled semantics.
- The file lacks an SPDX line and uses the older GPL boilerplate form.

## Test and Build Signals
- Build with I2C, GPIO, regmap, OF, and regulator support.
- Probe tests should cover both GPIO-present and GPIO-absent configurations.
- Runtime tests should set voltage selectors for VPOS and VNEG across the 4.0 V to 6.0 V range.
- Active-discharge tests should verify register-backed discharge disable and GPIO pulse timing.
