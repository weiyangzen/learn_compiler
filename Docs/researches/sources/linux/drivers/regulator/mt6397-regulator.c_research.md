# Research: sources/linux/drivers/regulator/mt6397-regulator.c

## Purpose

This driver registers the MT6397 PMIC regulator set through the MediaTek MT6397 MFD. It supports buck regulators, table-based LDOs, fixed-voltage rails, chip-revision-specific voltage data, and buck mode/status handling.

## Important APIs and Data Structures

- `struct mt6397_regulator_info` wraps `struct regulator_desc` with status mask, voltage-on register, voltage-control register, and force-PWM mode metadata.
- `MT6397_BUCK`, `MT6397_LDO`, and `MT6397_REG_FIXED` populate `mt6397_regulators[]` by `MT6397_ID_*`.
- `mt6397_volt_range_ops`, `mt6397_volt_table_ops`, and `mt6397_volt_fixed_ops` define regulator operations for buck, LDO, and fixed rails.
- `mt6397_set_buck_vosel_reg()` adjusts active buck voltage selector registers based on PMIC voltage-control state.

## Control Flow

Probe obtains the parent `struct mt6397_chip`, calls `mt6397_set_buck_vosel_reg()` to select the correct buck VOSEL register for rails controlled by the alternate `vselon_reg`, reads `MT6397_CID`, adjusts the VGP2 voltage table for revision `MT6397_REGULATOR_ID91`, and registers all `MT6397_MAX_REGULATOR` descriptors. Buck mode operations update or read the force-PWM register bit and map it to `REGULATOR_MODE_FAST` or `REGULATOR_MODE_NORMAL`. Status reads inspect the descriptor's enable register and rail-specific `qi` bit.

## Dependencies

The driver depends on the MT6397 MFD core for the PMIC regmap and parent device, MT6397 register and regulator ID headers, DT binding mode constants, and regulator framework helpers. It binds as a platform driver named `mt6397-regulator`.

## Integration Points

OF matching uses `mediatek,mt6397-regulator` for the platform device and per-regulator `of_match` names such as `buck_vcore`, `buck_vgpu`, `ldo_vio28`, and `ldo_vibr`. Consumers interact through regulator APIs. The parent MFD supplies the chip revision and shared regmap.

## Risks

The global descriptor table is modified during probe: buck `vsel_reg` may be replaced with `vselon_reg`, and VGP2's voltage table may be swapped for a specific revision. Multiple device instances would therefore share mutated state. The status path reads the enable register but tests `qi` bits that differ between bucks and LDOs; register definitions must remain consistent with hardware status bit placement. Unsupported mode values produce errors, so OF mode constants must match `mt6397_map_mode()`.

## Test and Build Signals

Build should include MT6397 MFD headers and regulator DT bindings. Probe validation should check successful chip ID read, correct buck VOSEL register selection on hardware with voltage-control bits set, revision-specific VGP2 table selection, and registration of all rails. Runtime tests should cover buck voltage and mode changes, LDO table voltages, fixed rail enable/status, and OF constraints.
