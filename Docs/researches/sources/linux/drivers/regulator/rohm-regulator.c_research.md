# Research: sources/linux/drivers/regulator/rohm-regulator.c

## Purpose
This file provides generic helper functions used by ROHM PMIC regulator drivers. It is not a standalone regulator device driver; it exports shared DVS setup and restricted voltage-setting behavior for PMICs that have state-specific voltage registers or unsafe live voltage changes.

## Important APIs/Data Structures
- `rohm_regulator_set_dvs_levels()` is exported and applies `struct rohm_dvs_config` mappings to a regulator descriptor and regmap.
- `set_dvs_level()` reads ROHM-specific OF voltage properties and writes matching selector values into run, idle, suspend, LPSR, or SNVS DVS registers.
- `rohm_regulator_set_voltage_sel_restricted()` is exported and rejects voltage changes while a regulator is enabled.
- `struct rohm_dvs_config` and DVS level bit definitions are provided by `linux/mfd/rohm-generic.h`.

## Control Flow
`rohm_regulator_set_dvs_levels()` iterates through valid DVS level bits in `dvs->level_map`. For each enabled level it selects the property name and target register/mask pair, then calls `set_dvs_level()`. `set_dvs_level()` skips absent properties, treats a configured voltage of zero as a request to disable the optional on-mask, validates support for voltage masks, searches the regulator descriptor's linear voltage table, and writes the selector when an exact voltage is found.

## Dependencies
The helpers depend on OF property parsing, regmap updates, and regulator descriptor voltage-listing helpers. They explicitly support simple linear descriptors and linear-range descriptors, but reject pickable-range bitfields.

## Integration Points
ROHM regulator drivers can call `rohm_regulator_set_dvs_levels()` during probe after constructing a descriptor and before or around regulator registration. Drivers can use `rohm_regulator_set_voltage_sel_restricted` in their regulator ops for rails that must be disabled before voltage changes.

## Risks
Voltage matching requires an exact microvolt value; unsupported values only produce `pr_warn()` after scanning all selectors, so a typo may not fail probe. Pickable range selectors are deliberately unsupported. A zero voltage can disable a DVS state only if the config supplies an on-mask. The restricted setter depends on the descriptor's `is_enabled` op behaving correctly.

## Test/Build Signals
Build signals are successful compilation and symbol export resolution for ROHM PMIC drivers. Runtime validation should cover each `rohm,dvs-*-voltage` property, exact selector programming, absent properties being ignored, zero-valued disable behavior, and `-EBUSY` from restricted voltage setting while a regulator is enabled.
