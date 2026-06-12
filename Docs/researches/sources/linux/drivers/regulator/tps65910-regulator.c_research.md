# Research: sources/linux/drivers/regulator/tps65910-regulator.c

## Purpose
This file implements the regulator child driver for TPS65910 and TPS65911 PMICs. It exposes chip-specific DCDC and LDO rails, handles custom DCDC voltage-selector math, supports regulator mode changes, and configures external sleep-control routing.

## Important APIs and Data Structures
- `struct tps_info` describes each rail name, input supply name, voltage table or selector count, and enable time.
- `struct tps65910_reg` stores dynamic descriptors, parent MFD pointer, registered regulator devices, selected info table, control-register callback, and external sleep-control tables.
- `tps65910_get_ctrl_register()` and `tps65911_get_ctrl_register()` map regulator IDs to PMIC control registers.
- Regulator ops are split across DCDC, fixed VDD3, VBB, TPS65910 LDO/table rails, and TPS65911 LDO/formula rails.
- `tps65910_set_ext_sleep_config()` programs EN1/EN2/EN3/SLEEP routing and sleep keep/off registers.

## Control Flow
Probe obtains platform data or parses OF regulator children, allocates driver state, sets device control to I2C-selected supply control, chooses TPS65910 or TPS65911 rail tables based on parent chip ID, applies the TPS65910 DCDC clock-sync erratum workaround, allocates descriptor/info/rdev arrays, and registers each rail.

For each regulator, probe builds a descriptor dynamically, chooses ops by regulator ID and chip variant, configures external sleep control, fills enable register and mask, then calls `devm_regulator_register()`. Shutdown clears external sleep configuration on all registered rails so boot-critical outputs are not left dependent on external signals.

Voltage selection for TPS65910 VDD1/VDD2 and TPS65911 VDDCTRL uses custom operational/sleep register logic and selector normalization. TPS65911 LDO voltages are computed from formulas with low selectors collapsed to 1 V.

## Dependencies
- Parent TPS65910 MFD with regmap and chip ID helpers.
- Regulator core and OF regulator matching.
- Platform data or OF properties, including optional `ti,regulator-ext-sleep-control`.
- Register and bit definitions from `linux/mfd/tps65910.h`.

## Integration Points
- Platform driver name and alias are `tps65910-pmic`.
- TPS65910 OF names include `vrtc`, `vio`, `vdd1`, `vdd2`, `vdd3`, `vdig1`, `vdig2`, `vpll`, `vdac`, `vaux1`, `vaux2`, `vaux33`, `vmmc`, and `vbb`.
- TPS65911 OF names replace several TPS65910 rails with `vddctrl` and `ldo1` through `ldo8`.
- External sleep control integrates board power sequencing with PMIC EN pins and sleep input behavior.

## Risks
- External sleep-control flags must select at most one external input; invalid combinations return errors but probe only warns.
- DCDC selector math writes multiple registers and ignores regmap write return values in some set paths.
- Shutdown reconfiguration changes PMIC sleep-control state and must match bootloader expectations.
- Dynamic descriptors depend on chip ID and regulator index alignment across tables, OF matches, and MFD IDs.

## Test and Build Signals
- Build with TPS65910 MFD, OF, regmap, and regulator support.
- Probe tests should cover TPS65910 and TPS65911 tables and OF parsing.
- Runtime tests should exercise DCDC voltage selection, LDO voltage read/write, and mode transitions among normal, idle, and standby.
- Power-sequencing tests should validate external sleep-control programming and shutdown cleanup.
