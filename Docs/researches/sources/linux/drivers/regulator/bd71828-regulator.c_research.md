# Research: sources/linux/drivers/regulator/bd71828-regulator.c

## Purpose
This file implements regulator support for ROHM BD71828 and BD72720 PMIC variants. It registers buck and LDO rails, configures DVS state voltages from device tree, applies small chip-specific initialization writes, and handles BD72720 BUCK10's special LDON_HEAD auto-adjust mode.

## Important APIs and Data Structures
- `struct reg_init` describes a simple probe-time `regmap_update_bits()` initialization.
- `struct bd71828_regulator_data` contains a `regulator_desc`, a `rohm_dvs_config`, and optional initialization writes.
- `bd71828_rdata[]` and `bd72720_rdata[]` are chip-specific descriptor templates.
- Linear-range arrays describe voltage maps for BD71828 buck/LDO rails and BD72720 buck/LDO rails.
- `bd71828_buck_ops`, `bd71828_dvs_buck_ops`, `bd71828_ldo_ops`, `bd71828_ldo6_ops`, `bd72720_regulator_ops`, and `bd72720_buck10_ldon_head_op` separate voltage, DVS, ramp, and restricted BUCK10 operation sets.

## Control Flow
`buck_set_hw_dvs_levels()` is the common DT parse callback for DVS-capable rails. It retrieves the wrapping `bd71828_regulator_data` and calls `rohm_regulator_set_dvs_levels()`.

`bd71828_ldo6_parse_dt()` reads per-state DVS voltage properties for LDO6. It treats a zero voltage as a request to clear the corresponding state enable mask and a nonzero voltage as a request to enable that state. This handles LDO6's state enable behavior even though normal voltage programming is not exposed there.

For BD72720, `bd72720_dt_parse()` finds the parent `regulators` node and calls `bd72720_buck10_ldon_head_mode()`. If the `buck10` child has `rohm,ldon-head-microvolt`, BUCK10's ops are replaced with enable/disable-only operations because voltage follows LDO1-LDO4 automatically. The function also writes the LDON_HEAD setting, clamping unsupported values above 300 mV.

`bd71828_probe()` selects the descriptor template by platform chip type, duplicates it with `devm_kmemdup()` so per-instance mutation is safe, optionally parses BD72720 BUCK10 DT, registers each regulator, and applies each descriptor's `reg_inits`.

## Dependencies
- Parent regmap from the ROHM MFD device.
- Chip constants from `linux/mfd/rohm-bd71828.h` and `linux/mfd/rohm-bd72720.h`.
- ROHM DVS helper APIs from `linux/mfd/rohm-generic.h`.
- Regulator core regmap helpers and DT parsing through `of_regulator.h`.
- Device tree regulator nodes named with uppercase BD71828 matches (`BUCK1`, `LDO1`, etc.) and lowercase BD72720 matches (`buck1`, `ldo1`, etc.), matching the descriptor tables.

## Integration Points
- Platform IDs `bd71828-pmic` and `bd72720-pmic` select the correct table through `ROHM_CHIP_TYPE_BD71828` and `ROHM_CHIP_TYPE_BD72720`.
- Probe-time `reg_inits` put selected DVS bucks under I2C/register control rather than GPIO/run-level control by default.
- Regulator framework callbacks provide voltage selection, ramp delay, enable state, and DVS state programming.
- BD72720 BUCK10 can participate as an enable-controlled supply for LDOs while hiding software voltage control in LDON_HEAD mode.

## Risks
- The BD71828 and BD72720 descriptor arrays have different naming conventions and register maps; accidental cross-use would break OF matching or register writes.
- `bd72720_buck10_ldon_head_mode()` mutates BUCK10 ops based on DT. If the DT property is present incorrectly, consumers lose voltage get/set access.
- Some rails share one voltage across multiple power states while only state enables differ; DVS DT parsing must not imply independent per-state voltages where hardware cannot support them.
- Init writes occur after registration. If constraints or consumers expect the pre-init control mode during registration, behavior could be surprising.

## Test and Build Signals
- Build should cover both BD71828 and BD72720 MFD headers.
- Probe tests should cover both platform IDs and confirm `devm_kmemdup()`-backed mutation does not alter static templates.
- DT tests should include BD71828 DVS state properties, LDO6 zero/nonzero state properties, and BD72720 BUCK10 `rohm,ldon-head-microvolt`.
- Runtime tests should verify ramp-delay setting on DVS bucks and enable-only behavior for BUCK10 when LDON_HEAD mode is configured.
