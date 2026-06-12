# Research: sources/linux/drivers/regulator/rt6245-regulator.c

## Purpose
This file implements an I2C regulator driver for Richtek RT6245, a regulator controlled through encoded write-only command bytes. It exposes one voltage regulator with GPIO-backed enable state, cached virtual registers, ramp delay, voltage selection, and device property initialization.

## Important APIs/Data Structures
- `struct rt6245_priv` stores optional enable GPIO and software enable state.
- Virtual register constants represent OCP level, OT level, power-good delay, slew rate, switch frequency, and output voltage.
- `rt6245_reg_write()` converts virtual register/value pairs into one-byte commands with parity checksum.
- `rt6245_reg_defaults[]` seeds the regmap cache for write-only virtual controls.
- `rt6245_regulator_desc` describes 437.5 mV to 1.3875 V output in 12.5 mV steps and a ramp delay table.

## Control Flow
Probe allocates private state, assumes enabled, requests optional enable GPIO high, waits for soft start, initializes a custom regmap with only `.reg_write`, applies optional Richtek properties into virtual registers, and registers one regulator. Enable drives GPIO high, waits, leaves cache-only mode, syncs cached register values, and marks enabled. Disable requires a GPIO, switches regmap to cache-only, marks dirty, drives GPIO low, and marks disabled.

## Dependencies
The driver depends on I2C SMBus byte writes, optional GPIO, regmap cache for virtual write-only registers, OF regulator init data, and regulator core.

## Integration Points
The compatible is `richtek,rt6245`. The I2C node can include optional `enable` GPIO and Richtek properties for OCP, OT, PG delay, switch frequency, plus standard regulator constraints.

## Risks
There is no hardware read path or chip ID validation. Software enable state can diverge from hardware. Disabling without an enable GPIO returns `-EINVAL`. Property values are read as raw `u8` and written through virtual registers without explicit range validation beyond command encoding.

## Test/Build Signals
Build with I2C, GPIO, regmap, OF regulator, and regulator support. Runtime tests should verify encoded command bytes and checksum parity, regcache sync after re-enable, property writes, voltage and ramp selector command generation, and no-GPIO disable behavior.
