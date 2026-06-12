# Research: sources/linux/drivers/regulator/rtq6752-regulator.c

## Purpose
This file implements an I2C regulator driver for the Richtek RTQ6752 dual positive/negative AVDD supply. It exposes two voltage regulators, `rtq6752-pavdd` and `rtq6752-navdd`, with linear 5.0 V to 7.3 V selector ranges, shared chip enable GPIO handling, active discharge support, and fault reporting.

## Important APIs and Data Structures
The key private state is `struct rtq6752_priv`, which stores the `regmap`, optional `enable_gpio`, a mutex, and an `enable_flag` bitmap tracking which regulator rails are active. `rtq6752_regulator_ops` uses standard regmap-backed regulator helpers for voltage selection, enable state, active discharge, and custom enable/disable wrappers. `rtq6752_regulator_descs` defines the two rails, their VSEL registers, enable bits in `RTQ6752_REG_CHSWITCH`, and active discharge bits in `RTQ6752_REG_OPTION1`. The `rtq6752_regmap_config` uses 8-bit registers/values, Maple cache, defaults, and marks the fault register volatile.

## Control Flow
`rtq6752_probe()` allocates state, requests the optional `enable` GPIO high, waits for I2C readiness, initializes regmap, programs minimum on-delay and soft-start delay registers, then registers both regulator descriptors. `rtq6752_set_vdd_enable()` powers the chip through the GPIO if this is the first enabled rail, exits cache-only mode, syncs cached register state, marks the rail active, and delegates to `regulator_enable_regmap()`. `rtq6752_set_vdd_disable()` disables the rail, clears its bit, and when no rails remain active puts regmap into cache-only mode, marks it dirty, and drives the GPIO low. `rtq6752_get_error_flags()` reads `RTQ6752_REG_FAULT` and maps rail-specific fault bits to `REGULATOR_ERROR_REGULATION_OUT`.

## Dependencies
The driver depends on the Linux I2C, GPIO descriptor, mutex, regmap, and regulator frameworks. Device-tree matching uses compatible `richtek,rtq6752` with regulator child nodes under `regulators` named `pavdd` and `navdd`.

## Integration Points
The module is registered with `module_i2c_driver(rtq6752_driver)`. Regulator consumers see the two named rails through the regulator core. Optional board-level power gating is integrated through the `enable` GPIO, while voltage, active discharge, and enable bits are managed through the RTQ6752 regmap.

## Risks
The enable/disable sequence relies on `enable_flag` staying consistent with successful regulator-core operations; a regmap or GPIO failure during transitions can leave cached state and hardware state out of sync. The fault mapping is minimal and only reports regulation-out for two fault bits. The probe assumes the chip is initially enabled after requesting the GPIO high and sets both enable bits in `enable_flag`, which may not reflect board hardware if no GPIO is present or reset defaults differ.

## Test and Build Signals
Build coverage comes from compiling this driver with I2C, GPIO, regmap, and regulator support enabled. Runtime validation should cover probe with and without the `enable` GPIO, independent enable/disable of both rails, regcache synchronization after full shutdown, voltage selector programming, active discharge changes, and `get_error_flags()` behavior when `RTQ6752_REG_FAULT` bits are asserted.
