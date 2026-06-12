# Research: sources/linux/drivers/regulator/atc260x-regulator.c

## Purpose

`atc260x-regulator.c` registers regulator rails for Actions Semi ATC2603C and ATC2609A PMICs. It provides descriptor tables for DCDC, LDO, switch LDO, fixed, bypass-capable, active-discharge, and pickable-range regulators.

## Important APIs and Data Structures

- `struct atc260x_regulator_data` stores fixed voltage rise times for DCDC and LDO regulators.
- Voltage ranges include ATC2603C DCDC ranges, ATC2609A DCDC ranges, and two ATC2609A LDO pickable range tables.
- Ops tables cover plain DCDC/LDO, bypass LDO, bypass plus active-discharge LDO, range-based DCDC, pickable-range LDO, fixed-voltage DCDC/LDO, and no-op fixed outputs.
- Descriptor macro families generate register descriptors for ATC2603C and ATC2609A rails with OF names under `regulators`.
- `atc2603c_reg_dcdc2_ver_b` provides a special DCDC2 descriptor for ATC2603C revision B.

## Control Flow

Probe gets the parent `struct atc260x`, allocates shared timing data, selects descriptor array and regulator count by `ic_type`, and adjusts timing or revision flags as needed. ATC2603C revision B uses the alternate DCDC2 descriptor during registration; all other rails use the selected table entry directly.

Voltage ramp callbacks return the fixed DCDC or LDO rise time only when the new selector is greater than the old selector. All enable, voltage selector, bypass, active-discharge, and pickable-range behavior is delegated to regulator regmap helpers through the selected ops table.

## Dependencies

- Parent ATC260x MFD state, including `ic_type`, `ic_ver`, device pointer, and regmap.
- Register definitions from `linux/mfd/atc260x/core.h`.
- Regulator framework regmap helpers and OF matching from descriptor metadata.

## Integration Points

- Registers as platform driver `atc260x-regulator`.
- Exposes ATC2603C and ATC2609A rails with child names such as `dcdc*`, `ldo*`, and `switchldo1`.
- Uses parent silicon revision to alter ATC2603C DCDC2 behavior.

## Risks

- Descriptor arrays are macro-generated and tightly coupled to PMIC register definitions, making copy/paste errors hard to see.
- ATC2603C LDO8 is included based on vendor driver behavior despite being undocumented in the referenced datasheet.
- Fixed ops omit enable/disable callbacks for some rails; this is intentional for fixed or always-on outputs but can surprise consumers.
- Voltage rise time is a fixed constant, not derived from actual voltage delta or hardware ramp settings.
- Unsupported parent `ic_type` fails probe and prevents all regulators from registering.

## Test and Build Signals

- Built as platform driver `atc260x-regulator`.
- Compile coverage should include both ATC2603C and ATC2609A register definitions.
- Runtime validation should cover both PMIC types, ATC2603C revision B DCDC2, enable/disable and voltage selection on DCDC/LDO rails, bypass and active-discharge regulators, pickable LDO ranges, and fixed/no-op outputs.
