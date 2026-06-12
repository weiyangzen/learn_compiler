# Research: sources/linux/drivers/regulator/bcm590xx-regulator.c

## Purpose
This file implements the Linux regulator subdriver for Broadcom BCM59054 and BCM59056 PMICs. It exposes the PMIC's LDOs, general-purpose LDOs, switching regulators, and VBUS output to the regulator framework using the regmap-backed helper operations.

The driver is an MFD child driver. It does not discover hardware itself; it receives the parent `struct bcm590xx`, selects regulator descriptor tables according to PMIC ID and analog revision, and registers all rails with `devm_regulator_register()`.

## Important APIs and Data Structures
- `struct bcm590xx_reg_data` wraps each `regulator_desc` with a rail type and the parent regmap selector (`BCM590XX_REGMAP_PRI` or `BCM590XX_REGMAP_SEC`).
- `struct bcm590xx_reg` stores the parent MFD pointer, selected descriptor array, and regulator count.
- `bcm590xx_ops_ldo`, `bcm590xx_ops_ldo_novolt`, `bcm590xx_ops_dcdc`, and `bcm590xx_ops_vbus` define regulator-framework operations. Most use generic helpers such as `regulator_enable_regmap`, `regulator_get_voltage_sel_regmap`, `regulator_list_voltage_table`, and `regulator_list_voltage_linear_range`.
- Descriptor macros (`BCM590XX_REG_DESC`, `BCM590XX_LDO_DESC`, `BCM590XX_SR_DESC`, plus BCM59054/BCM59056 wrappers) encode common fields: OF matching under the `regulators` node, register addresses, masks, enable polarity, voltage table/range data, and module ownership.
- Static descriptor arrays model the supported PMIC variants: `bcm59056_regs`, `bcm59054_regs`, and `bcm59054_a1_regs`.

## Control Flow
`bcm590xx_probe()` allocates a small driver state object, reads the parent MFD data via `dev_get_drvdata(pdev->dev.parent)`, then switches on `pmu_id`. BCM59054 additionally checks `rev_analog` to select the A1-specific table. Unsupported IDs fail with `-EINVAL`.

After selecting the table, the probe loop assigns `config.dev`, `config.driver_data`, and the correct regmap for each entry. Primary-regmap rails cover the main LDO and switching-regulator blocks, while secondary-regmap rails cover GPLDOs and VBUS. Each descriptor is then passed to `devm_regulator_register()`. A registration failure aborts probe with `dev_err_probe()`.

There are no custom voltage callbacks beyond the regulator core's regmap helpers. Runtime enable, disable, voltage selection, and voltage listing are delegated to the framework based on descriptor fields.

## Dependencies
- Parent MFD definitions and runtime data from `linux/mfd/bcm590xx.h`.
- Regmap instances supplied by the parent BCM590xx MFD (`regmap_pri` and `regmap_sec`).
- Linux regulator core APIs from `linux/regulator/driver.h`, `machine.h`, and `of_regulator.h`.
- Device tree regulator child nodes named by the descriptor `of_match` values under a `regulators` node.

## Integration Points
- Platform driver name and module alias are `bcm590xx-vregs`.
- The driver integrates as a child of the BCM590xx MFD driver and relies on the parent to populate PMIC identity, analog revision, device pointer, and regmaps.
- The regulator framework consumes the registered descriptors for board constraints, OF supply matching, and consumer lookups.
- VBUS is modeled as a fixed 5 V regulator controlled through the OTG control register on the secondary regmap.

## Risks
- Descriptor tables encode many register offsets and rail IDs manually. A mismatch between ID, register address, regmap, or voltage table would silently expose an incorrect rail.
- Enable polarity is inverted for most regulator descriptors; changing helper fields without preserving `enable_is_inverted` would invert runtime behavior.
- BCM59054 A1 uses a separate table, so fixes to common BCM59054 descriptors may need to be mirrored where appropriate.
- The `bcm590xx_ops_ldo_novolt` comment notes incomplete PMMODE support. MICLDO and similar rails with no voltage operation may need careful handling if PMMODE support is later added.

## Test and Build Signals
- Build coverage should include this file with `CONFIG_MFD_BCM590XX` and regulator support enabled.
- Probe-time signals are successful registration of all selected rails for BCM59054, BCM59054 A1, and BCM59056.
- Device-tree smoke tests should confirm matching under `regulators` for rail names such as `rfldo`, `csr`, `gpldo1`, and `vbus`.
- Runtime tests should exercise enable/disable and voltage selection on representative LDO and SR rails and verify VBUS fixed-voltage behavior.
