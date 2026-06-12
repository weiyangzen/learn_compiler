# Research: sources/linux/drivers/regulator/pf1550-regulator.c

## Purpose
This platform driver registers the regulator block of an NXP PF1550 PMIC whose parent MFD driver owns the regmap and PMIC-wide data. It exposes three switchers, VREFDDR, and three LDOs, including standby enable and standby voltage behavior.

## Important APIs/Data Structures
`struct pf1550_desc` wraps `struct regulator_desc` with standby voltage and standby enable register fields. `struct pf1550_regulator_info` stores the parent PF1550 data, copied regulator descriptors, and registered regulator devices. The static `pf1550_regulators[]` table is built by macros for switchers, fixed VREF, and LDOs. Regulator ops cover table-backed SW1 fallback, linear SW2-style switchers, table LDOs, linear LDOs, and fixed regulators.

## Control Flow
`pf1550_regulator_probe()` obtains the parent `pf1550_ddata`, retrieves the parent regmap, copies the descriptor table, adjusts SW1/SW2 descriptors when DVS is disabled by OTP, registers all regulators, stores driver data, and requests the eleven platform IRQs. Voltage operations are mostly regulator-core regmap helpers. Suspend enable/disable callbacks set standby bits, while suspend voltage callbacks map a requested voltage and write the standby voltage register.

## Dependencies
The driver depends on the PF1550 MFD header and parent driver for register definitions, platform IRQ resources, regmap, and DVS OTP state. It also depends on regulator core helpers and platform-driver registration.

## Integration Points
The platform device ID is `pf1550-regulator`, normally instantiated by the PF1550 MFD. Regulator nodes are expected under `regulators` with names such as `sw1`, `sw2`, `sw3`, `vrefddr`, and `ldo1` through `ldo3`. IRQs from the parent platform device are translated into regulator notifier events for over-current warning/error and over-temperature.

## Risks
`pf1550_set_ramp_delay()` divides `6250 / ramp_delay` after only checking `ramp_delay < 0 || ramp_delay > 6250`; a zero ramp delay would divide by zero. The IRQ handler searches by IRQ number but reports several switcher fault cases against `SW3` and LDO fault cases against `LDO3`, which may not identify the originating regulator. The `PF_LDO1` macro repeats the `.ops` initializer. Correct behavior depends on the parent MFD providing the expected IRQ ordering and DVS flags.

## Test/Build Signals
Build with the PF1550 MFD and regulator support. Runtime checks should confirm parent regmap discovery, all seven regulator registrations, SW1/SW2 descriptor changes when DVS is disabled, standby voltage writes, ramp-delay programming, and notifier events for all platform IRQ indices.
