# Research: sources/linux/drivers/regulator/max77650-regulator.c

## Purpose
This platform driver registers the regulator outputs of MAX77650/MAX77651 charger/PMIC devices: one LDO and three SIMO buck-boost rails, with variant-specific voltage handling for MAX77651 SBB rails.

## Important APIs/data structures
`struct max77650_regulator_desc` wraps a `regulator_desc` with two configuration register addresses. LDO and SBB ops implement custom enable-bit interpretation plus standard voltage/current/active-discharge helpers. MAX77651 SBB1 uses pickable linear ranges via `max77651_sbb1_volt_ranges[]`; SBB current limits use `max77650_current_limit_table[]`.

## Control flow
`max77650_regulator_probe()` inherits the parent OF node if needed, gets the parent regmap, reads `MAX77650_REG_CID`, selects the correct descriptor set for MAX77650 or MAX77651, and registers four regulators. Enable/disable operations write the low enable-control nibble in each rail's B register.

## Dependencies
The driver depends on the MAX77650 MFD parent for regmap and CID definitions, platform devices, OF matching, and regulator core regmap helpers.

## Integration points
It binds as platform compatible `maxim,max77650-regulator`. Regulator child nodes live under `regulators` and are matched as `ldo`, `sbb0`, `sbb1`, and `sbb2`; supplies are named `in-ldo`, `in-sbb0`, and `in-sbb1`.

## Risks
Unknown CID values abort probe, so new silicon revisions require descriptor updates. MAX77650 and MAX77651 have different SBB voltage semantics; wrong CID decoding would expose unsafe voltage tables. Custom enable logic treats any value other than the disabled pattern as enabled.

## Test/build signals
Build with MAX77650 MFD and regulator support. Runtime validation should show four regulators, correct MAX77650/MAX77651 descriptor selection, readable CID, and working current-limit/active-discharge controls on SBB rails.
