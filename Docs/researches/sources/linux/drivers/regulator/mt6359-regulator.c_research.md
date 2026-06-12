# Research: sources/linux/drivers/regulator/mt6359-regulator.c

## Purpose

This driver registers the voltage regulators exposed by the MediaTek MT6359 and MT6359P PMICs. It presents buck, linear LDO, table-based LDO, and fixed-voltage rails to the Linux regulator framework and hides chip-version differences behind two regulator descriptor tables.

## Important APIs and Data Structures

- `struct mt6359_regulator_info` wraps `struct regulator_desc` with status, force-PWM, and low-power mode register metadata.
- `MT6359_BUCK`, `MT6359_LDO_LINEAR`, `MT6359_LDO`, `MT6359_REG_FIXED`, and `MT6359P_LDO1` build indexed descriptors keyed by `MT6359_ID_*`.
- `mt6359_volt_linear_ops`, `mt6359_volt_table_ops`, `mt6359_volt_fixed_ops`, and `mt6359p_vemc_ops` provide the regulator framework callbacks.
- Voltage tables such as `vsim1_voltages`, `vibr_voltages`, `vemc_voltages`, and `vemc_voltages_1` encode sparse selector-to-microvolt maps, with `0` entries for unsupported selectors.

## Control Flow

`mt6359_regulator_probe()` obtains the parent `struct mt6397_chip`, reads `MT6359P_HWCID`, selects `mt6359_regulators` or `mt6359p_regulators`, and registers `MT6359_MAX_REGULATOR` descriptors with `devm_regulator_register()`. Normal regulator enable, disable, voltage selection, and status queries are delegated to regmap helper callbacks. Buck mode changes flow through `mt6359_regulator_set_mode()`, which updates force-PWM or low-power registers depending on the requested Linux mode and the current mode. MT6359P VEMC voltage access first reads the hardware trapping mode and selects either the base VEMC VOSEL register or the `+0x2` alternate register while temporarily unlocking TMA writes.

## Dependencies

The driver depends on the MT6397 MFD parent for `mt6397->regmap` and device data, MediaTek MT6359/MT6359P register definitions, regulator core helpers, and OF regulator matching through descriptor `of_match` and `regulators_node = "regulators"`. It registers as a platform driver named `mt6359-regulator`.

## Integration Points

Device tree regulator child nodes are matched by names such as `buck_vs1`, `ldo_vemc`, and the other descriptor `of_match` strings. The parent MFD instantiates this platform device and supplies the shared PMIC regmap. Consumers interact only through standard regulator framework APIs; mode mapping is exposed through `of_map_mode = mt6359_map_mode` for buck descriptors.

## Risks

The descriptor table must stay exactly aligned with `MT6359_ID_*` and `MT6359_MAX_REGULATOR`; an enum/table mismatch can register the wrong rail metadata. `mt6359_regulator_set_mode()` calls `mt6359_regulator_get_mode()` and stores the unsigned-mode return in an `int`, so regmap read errors must remain negative to be detected by the switch logic. VEMC register selection depends on hardware trap values of only `0` or `1`; unexpected values fail with `-EINVAL`. Sparse voltage tables contain zero entries, so consumers relying on selector iteration must tolerate unsupported voltages.

## Test and Build Signals

Useful build signals are successful compilation with the MT6397 MFD and MT6359 register headers enabled. Runtime probe should log no `failed to register` messages and should expose all `MT6359_MAX_REGULATOR` rails. Functional tests should exercise buck mode transitions, status reads, VEMC get/set on MT6359P hardware, and device-tree voltage constraints for both MT6359 and MT6359P variants.
