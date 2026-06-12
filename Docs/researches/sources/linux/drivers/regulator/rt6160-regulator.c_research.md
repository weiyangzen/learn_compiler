# Research: sources/linux/drivers/regulator/rt6160-regulator.c

## Purpose
This file implements a single-output I2C buck-boost regulator driver for Richtek RT6160 and RT6166 IDs. It supports optional hardware enable GPIO power gating, regcache synchronization, VSEL polarity selection, ramp delay, suspend voltage, mode control, and error flag reporting.

## Important APIs/Data Structures
- `struct rt6160_priv` stores the dynamic descriptor, optional enable GPIO, regmap, software enable state, and device ID.
- `rt6160_regulator_ops` includes custom enable/disable/is_enabled and standard regmap-backed voltage/mode/ramp operations.
- `rt6160_ramp_tables[]` maps ramp delay selections.
- `rt6160_regmap_config` uses a flat cache, access filters, and marks the status register volatile.

## Control Flow
Probe reads VSEL polarity, requests optional `enable` GPIO high, waits for I2C readiness, initializes regmap, reads and validates vendor ID, fills descriptor fields including RT6160 vs RT6166 minimum voltage, and registers one regulator. Enable drives the GPIO high if present, disables cache-only mode, and syncs regcache. Disable requires a GPIO, marks regcache cache-only and dirty, drives GPIO low, and clears software enable state.

## Dependencies
The driver depends on I2C, optional GPIO, regmap cache support, firmware properties, OF regulator init data, and the regulator framework.

## Integration Points
The compatible is `richtek,rt6160`; the hardware ID distinguishes RT6160 and RT6166. The I2C node can include `richtek,vsel-active-low` and an optional `enable` GPIO.

## Risks
If no enable GPIO exists, `enable()` returns success but `disable()` returns `-EINVAL`, making disable unsupported despite the regulator exposing a disable op. `get_mode()` returns a raw regmap error rather than `REGULATOR_MODE_INVALID`. RT6166 uses a lower minimum voltage but the descriptor still uses `RT6160_N_VOUTS`, so supported max voltage differs from the RT6166 macro typo/commented maximum.

## Test/Build Signals
Build with I2C, GPIO, regmap cache, OF regulator, and regulator support. Runtime tests should cover both vendor IDs, optional GPIO and no-GPIO behavior, cache sync after re-enable, VSEL polarity, suspend voltage programming, ramp delays, and error flags from hot-die, UV, OC, TSD, and PG status bits.
