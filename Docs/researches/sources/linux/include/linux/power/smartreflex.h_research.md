# Research: sources/linux/include/linux/power/smartreflex.h

## Purpose
Defines OMAP SmartReflex adaptive voltage scaling registers, bit fields, platform data, class-driver hooks, and public enable/disable APIs.

## Important APIs/data structures
Macros define SmartReflex register offsets, config/status masks, IRQ bits, clock-length values, and OMAP3430 defaults. `enum sr_instance` names MPU, CORE, and IVA instances. `struct omap_sr` stores runtime device state, clocks, IRQ, voltage domain, debugfs, calibration values, and MMIO base. Platform/class data structures include `omap_sr_pmic_data`, `omap_smartreflex_dev_attr`, `omap_sr_class_data`, `omap_sr_nvalue_table`, and `omap_sr_data`. APIs include `omap_sr_enable()`, `omap_sr_disable()`, `omap_sr_disable_reset_volt()`, `sr_enable()`, `sr_disable()`, configuration helpers, and `sr_register_class()`.

## Control flow
Platform data describes each SR instance and n-value calibration. The SR driver configures registers, enables error generation or min/max mode, notifies a class driver, and adjusts voltage-domain behavior through class/PMIC hooks.

## Dependencies
Depends on OMAP voltage domains, platform devices, clocks, debugfs, MMIO, udelay, and optional `CONFIG_POWER_AVS_OMAP`. Public high-level APIs become no-ops when that config is disabled.

## Integration points
Connects OMAP SoC voltage domains, PMIC initialization, adaptive voltage scaling class drivers, interrupt handling, and debugfs diagnostics.

## Risks
Register masks differ between SR IP versions; using V1/V2 bits incorrectly can break voltage control. Calibration/n-value errors affect silicon voltage safety. Timeout loops are busy waits and must remain bounded.

## Test/build signals
Build with and without OMAP AVS. Runtime signals include class registration, SR enable/disable, expected IRQ/status notifications, stable voltage-domain operation, and no timeout failures during disable/ack paths.
