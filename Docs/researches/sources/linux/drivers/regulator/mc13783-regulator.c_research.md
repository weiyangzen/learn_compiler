# Research: sources/linux/drivers/regulator/mc13783-regulator.c

## Purpose
This file supplies the chip-specific regulator table and platform driver for the Freescale MC13783 PMIC. It builds on the shared MC13xxx regulator core to expose MC13783 switchers, LDOs, GPO rails, and fixed outputs.

## Important APIs/Data Structures
The file defines register and bit-mask constants for MC13783 switcher, regulator setting, regulator mode, and power-misc registers. Voltage selector arrays such as `mc13783_sw1x_val[]`, `mc13783_sw2x_val[]`, and per-LDO tables describe supported voltages. `mc13783_regulators[]` is an array of `struct mc13xxx_regulator` entries produced by the MC13xxx macros. `mc13783_gpo_regulator_ops` overrides the shared fixed-regulator behavior for GPO and power-gate controls, using `mc13783_powermisc_rmw()` for special shared-register updates.

## Control Flow
`mc13783_regulator_probe()` gets the parent `struct mc13xxx`, determines the number of regulators from device tree or platform data, allocates `struct mc13xxx_regulator_priv`, and attaches the MC13783 regulator table. If DT is present, `mc13xxx_parse_regulators_dt()` maps regulator child node names to table indices; otherwise platform data supplies IDs and constraints. Each selected `regulator_desc` is registered with driver data pointing back to the shared private state. Runtime enable, disable, voltage, and fixed-voltage operations mostly come from `mc13xxx_regulator_ops` or `mc13xxx_fixed_regulator_ops`, while GPO controls use MC13783-local callbacks.

## Dependencies
The file depends on the MC13xxx MFD API, `mc13xxx.h`, platform-device support, regulator core, machine constraints, and module infrastructure. It requires shared core symbols exported by `mc13xxx-regulator-core.c`, including DT parsing and common regulator ops.

## Integration Points
The platform driver name is `mc13783-regulator`, with `subsys_initcall()` registration and a module alias for platform autoloading. The parent MFD provides register locking and read-modify-write helpers. Device tree integration is through the parent PMIC `regulators` child, where each child node name must match a descriptor name in `mc13783_regulators[]`.

## Risks
The GPO/power-gate path touches shared `POWERMISC` bits and must preserve unrelated GPO and power-gate state. The driver trusts table IDs from platform data, so bad IDs can index the regulator array incorrectly. DT parsing silently ignores unknown children after a warning and shrinks `priv->num_regulators`, so board files should verify every intended rail was registered.

## Test/Build Signals
Build tests should include this file with `mc13xxx-regulator-core.c` and MC13xxx MFD support. Probe tests should cover DT and platform-data registration, zero-regulator rejection, unknown DT child warnings, GPO enable/disable/is_enabled behavior, and representative switcher/LDO selector read-write paths through the shared core.
