# Research: sources/linux/drivers/regulator/mt6363-regulator.c

## Purpose

This driver exposes the regulators in the MediaTek MT6363 PMIC over SPMI. It supports buck and LDO rails, protected buck/TMA writes, low-power and force-continuous mode control, load-based operating-mode updates, and over-current interrupt mapping.

## Important APIs and Data Structures

- `struct mt6363_regulator_info` extends `struct regulator_desc` with mode registers, hardware low-power state, load thresholds, operating-mode backup fields, delayed IRQ work, and PMIC hwirq/virq numbers.
- Descriptor macros `MT6363_BUCK`, `MT6363_LDO_LINEAR_OPS`, `MT6363_LDO_LINEAR_CAL_OPS`, and `MT6363_LDO_VT` encode the different rail classes.
- `mt6363_vreg_setclr_ops`, `mt6363_ldo_linear_ops`, `mt6363_ldo_vtable_ops`, `mt6363_ldo_vemc_ops`, and `mt6363_ldo_va15_ops` select the correct regulator operation set per rail.
- `mt6363_spmi_register_regmap()` creates a child SPMI device and initializes a 16-bit regmap using the platform node's `reg` base.

## Control Flow

Probe builds the SPMI regmap, performs an initial ignored read to wake a PMIC that may be in sleep mode, finds the interrupt parent, and maps every rail's PMIC hardware IRQ into a Linux virq. Each descriptor is registered with the regulator core and, for load-aware rails, the original operating-mode registers are backed up. Enable/disable for set/clear capable rails writes to `enable_reg + EN_SET_OFFSET` or `enable_reg + EN_CLR_OFFSET`. Mode setting may unlock protected buck registers, clear/set force-continuous mode, or toggle low-power bits. `set_load()` switches to normal operating configuration above the low-power current limit and restores backed-up settings below it. OCP support requests the mapped IRQ only when protection is enabled; the ISR disables the IRQ, sends an over-current notification if the rail is enabled, and re-enables it through delayed work.

## Dependencies

The driver depends on SPMI core APIs, regmap SPMI extension support, OF IRQ domains, MT6363 register definitions, and regulator framework helpers. It binds to `mediatek,mt6363-regulator` as an asynchronous platform driver.

## Integration Points

Device tree supplies the platform node, SPMI parent, `reg` base, and interrupt parent. Regulator consumers match names such as `vbuck1`, `vsram-cpul`, `vemc`, and RF/UFS LDOs through descriptor `of_match` strings. The interrupt parent must map PMIC hwirq numbers with the SPMI USID as the first fwspec parameter.

## Risks

The file uses a global mutable `mt6363_regulators[]` table to store backup values, delayed work, and IRQ mappings, so multiple instances would share state. Protected writes must always relock BUCK_TOP or TMA keys; the VEMC path deliberately relocks even after failures. `mt6363_vemc_get_voltage_sel()` range matching is sensitive to selector bitfield encoding and should be checked carefully if voltage ranges change. If backing up operating-mode settings fails, the driver disables load-based behavior for that rail by clearing `lp_imax_uA`, reducing functionality but allowing probe to continue.

## Test and Build Signals

Build coverage needs SPMI, IRQ domain, regmap, and MT6363 headers. Probe testing should confirm SPMI child creation/removal actions, IRQ mapping for each hwirq, and regulator registration for the entire table. Runtime tests should exercise set/clear enable paths, buck FAST/NORMAL/IDLE mode transitions, `set_load()` above and below thresholds, VEMC trap-dependent voltage writes, VA15 protected writes, and OCP notification/re-enable behavior.
