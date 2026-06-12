# Research: sources/linux/drivers/regulator/da9062-regulator.c

## Purpose

`da9062-regulator.c` is the platform regulator driver for Dialog/Renesas DA9061 and DA9062 PMIC regulators. It registers all buck and LDO regulators exposed by the parent MFD device and implements voltage, current-limit, mode, suspend, status, and LDO over-current notification support through the Linux regulator framework.

## Important APIs and Data Structures

- `struct da9062_regulator_info` describes one regulator: `regulator_desc`, mode/suspend/sleep `reg_field`s, suspend voltage register, and over-current event bit.
- `struct da9062_regulator` stores per-instance runtime state, including copied descriptor, `rdev`, parent `struct da9062`, static info, and allocated `regmap_field` handles.
- `struct da9062_regulators` owns the flexible array of registered regulators and optional `LDO_LIM` IRQ number.
- DA9061 and DA9062 regulator ID enums define the variant-specific registration order.
- `da9062_buck_a_limits[]` and `da9062_buck_b_limits[]` are current-limit selector tables used by buck descriptors.
- `da9062_buck_ops` and `da9062_ldo_ops` bind generic regmap voltage/current helpers to DA9062-specific mode, status, suspend, and enable behavior.
- `local_da9061_regulator_info[]` and `local_da9062_regulator_info[]` are the static regulator descriptor tables selected from `chip->chip_type`.

## Control Flow

Probe obtains the parent MFD `struct da9062`, selects the DA9061 or DA9062 descriptor table, allocates one `struct da9062_regulator` per supported regulator, allocates any declared regmap fields, and registers each copied descriptor with `devm_regulator_register()`. Registration passes the parent regmap and per-regulator driver data so generic regulator helpers can update vsel, enable, and current fields.

Buck mode setters translate regulator framework modes to DA9063-compatible PMIC mode values. Buck mode reads prefer the mode field, then fall back to the sleep bit for manual/default cases. LDO mode control is binary normal versus standby through the sleep bit. Status helpers combine `regulator_is_enabled_regmap()` with the mode-specific mapping to return off, fast, normal, or standby status.

Suspend voltage maps a requested voltage through the linear descriptor, shifts the selector into the suspend vsel field, and updates the suspend voltage register. Suspend enable/disable flips the suspend enable field, while suspend mode writes either buck mode fields or LDO suspend sleep bits.

If the optional `LDO_LIM` IRQ is present, the threaded IRQ handler reads `DA9062AA_STATUS_D`, checks each LDO over-current bit from the descriptor metadata, and calls `regulator_notifier_call_chain()` with `REGULATOR_EVENT_OVER_CURRENT`.

## Dependencies

- Parent DA9061/DA9062 MFD core and register definitions from `linux/mfd/da9062/*`.
- Regmap and regmap-field APIs.
- Regulator framework driver, machine, and OF helper APIs.
- `dt-bindings/regulator/dlg,da9063-regulator.h` mode constants shared with the DA906x family.
- Platform-device binding named `da9062-regulators` and optional parent-provided `LDO_LIM` IRQ.

## Integration Points

- Registered as a platform driver via `subsys_initcall()` with alias `platform:da9062-regulators`.
- Consumed as a child of the DA9062 MFD device; it uses `pdev->dev.parent` for chip data and regmap.
- Exposes DA9061/DA9062 buck and LDO regulators to regulator consumers and device-tree regulator constraints.
- Emits regulator notifier events for LDO current-limit conditions.
- Uses generic regulator regmap helpers for enable, voltage selector, current limit, and linear voltage enumeration.

## Risks

- Descriptor arrays must stay exactly aligned with the regulator ID enums and PMIC variant register layout.
- The driver copies descriptors before filling type/owner; future descriptor fields requiring per-instance mutation must be copied before registration.
- Optional `LDO_LIM` absence is silently accepted; systems relying on over-current events need IRQ wiring validation.
- Buck mode fallback to the sleep bit can mask unexpected manual mode values by returning fast or standby.
- Suspend voltage update uses the descriptor mask and register metadata; mismatches can alter the wrong suspend selector bits.

## Test and Build Signals

- Build signal: this file should compile with DA9062 MFD, regmap, regulator, OF regulator, and platform-driver support enabled.
- Probe smoke: instantiate both DA9061 and DA9062 parent chip types and verify the expected regulator count registers.
- Runtime tests should exercise enable/disable, voltage selector, current limit, normal/suspend modes, suspend voltage, and status reads for bucks and LDOs.
- IRQ tests should simulate `DA9062AA_STATUS_D` LDO limit bits and verify exactly the affected `rdev`s receive over-current notifications.
