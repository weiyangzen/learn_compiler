# Research: sources/linux/drivers/regulator/qcom-pm8008-regulator.c

## Purpose
This platform driver registers the seven LDO regulators inside the Qualcomm PM8008 PMIC. It uses the parent device's secondary regmap and programs voltage selectors through little-endian millivolt registers.

## Important APIs/Data Structures
`struct pm8008_regulator` stores the shared regmap, per-regulator descriptor, and base address. `struct pm8008_regulator_data` defines each LDO's name, supply name, base, dropout, and voltage range. `pm8008_reg_data[]` lists two NLDOs and five PLDOs. Custom set/get voltage selector functions translate between regulator selectors and 16-bit millivolt register values.

## Control Flow
`pm8008_regulator_probe()` gets the parent `"secondary"` regmap, loops over the seven static regulator definitions, allocates a per-regulator object, fills descriptor fields, reads the stepper control register to calculate ramp delay, sets dropout and enable register fields, and registers each regulator. Voltage setting lists the selected voltage, rounds microvolts to millivolts, converts to little endian, and bulk-writes two bytes. Voltage getting bulk-reads two bytes, converts from little endian, and maps the read voltage back to a selector.

## Dependencies
The file depends on a parent PM8008 regmap named `"secondary"`, platform device binding, regulator core, linear range helpers, regmap bulk read/write, and endian conversion helpers.

## Integration Points
The platform device ID is `pm8008-regulator`, with driver name `qcom-pm8008-regulator`. Regulator child nodes are expected under `regulators` and match `ldo1` through `ldo7`. Supply names group LDO inputs such as `vdd-l1-l2`, `vdd-l3-l4`, and individual LDO supplies.

## Risks
The driver registers regulators with `config.dev = dev->parent` while allocation and error logging are on the child platform device, which is intentional for supply lookup but worth preserving carefully. The set-voltage path writes millivolts, so selector-to-register conversion depends on PM8008 using mV units. No OF match table is present in this file; instantiation depends on platform/MFD setup. Stepper-rate calculation assumes only the low two bits are meaningful.

## Test/Build Signals
Build with REGMAP, REGULATOR, and PM8008 platform support. Runtime checks should confirm access to the `"secondary"` regmap, registration of all seven LDOs, correct supply names, voltage set/get round trips through little-endian millivolt registers, ramp-delay derivation from stepper control bits, and enable/disable through each LDO base register.
