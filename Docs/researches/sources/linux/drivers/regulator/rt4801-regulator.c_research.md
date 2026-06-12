# Research: sources/linux/drivers/regulator/rt4801-regulator.c

## Purpose
This file implements an I2C regulator driver for the Richtek RT4801 display bias supply. It exposes separate positive and negative display bias regulators, `DSVP` and `DSVN`, with optional dedicated GPIO enables.

## Important APIs/Data Structures
- `struct rt4801_priv` stores the device pointer, per-output enable GPIOs, a software enable bitmask, and cached voltage selectors.
- `rt4801_regulator_descs[]` describes `DSVP` and `DSVN` as 4.0 V to 6.0 V rails in 100 mV steps, using `RT4801_REG_VOP` and `RT4801_REG_VON`.
- `rt4801_of_parse_cb()` can bind per-regulator `enable-gpios` from child regulator nodes.
- Custom ops cache voltage selections while rails are off and restore them during enable.

## Control Flow
Probe allocates private data, assumes both outputs were enabled by firmware, initializes the I2C regmap, gets optional indexed `enable` GPIOs, reads initial selector values from both voltage registers, and registers both regulators. `set_voltage_sel()` writes to hardware only if the software enable flag is set, otherwise it updates the cached selector. `enable()` drives the optional GPIO high, writes the cached selector to the voltage register, and marks the regulator enabled. `disable()` drives the GPIO low when present and clears the software flag.

## Dependencies
The driver depends on I2C, GPIO consumer APIs, regmap, OF parsing, and regulator core. It has no IRQ path and does not validate a chip ID.

## Integration Points
The OF compatible is `richtek,rt4801`. Regulator child nodes match `DSVP` and `DSVN`; both top-level indexed enable GPIOs and child-node `enable-gpios` may feed the same private GPIO array.

## Risks
Enabled state is software-tracked and initialized as both rails on, so it can diverge from hardware if boot state differs. Missing dedicated GPIOs only warn and do not prevent software enable state changes. The child `of_parse_cb` silently ignores GPIO request failures by clearing the pointer, which may hide DT wiring problems.

## Test/Build Signals
Build with I2C, GPIO, regmap, OF, and regulator support. Runtime tests should verify initial selector caching, per-rail GPIO control, voltage changes while disabled, and restore-on-enable behavior for both DSVP and DSVN.
