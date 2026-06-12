# Research: sources/linux/drivers/ata/ahci_imx.c

## Purpose
`ahci_imx.c` is the Freescale/NXP i.MX AHCI platform driver covering i.MX53, i.MX6Q, i.MX6QP, and i.MX8QM. It is one of the most SoC-specific drivers in this subset: it configures PHY and GPR tuning registers, manages multiple clocks and PHYs, exposes a temperature sensor path on older SoCs, handles no-device power-down behavior, and customizes reset/error recovery.

## Important APIs/Data Structures
- `enum ahci_imx_type`: SoC discriminator for i.MX53/6Q/6QP/8QM.
- `struct imx_ahci_priv`: stores clocks, regmap, PHY handles, derived PHY parameters, calibration PHYs, and state flags like `no_device` and `first_time`.
- PHY CR bus helpers: `imx_phy_crbit_assert()`, `imx_phy_reg_addressing()`, `imx_phy_reg_write()`, `imx_phy_reg_read()`.
- `imx_sata_phy_reset()`: SoC-specific PHY reset procedure.
- Temperature path: `read_adc_sum()`, `__sata_ahci_read_temperature()`, `sata_ahci_show_temp()`, and the thermal/hwmon registration tables.
- Power helpers: `imx8_sata_enable()`, `imx_sata_enable()`, `imx_sata_disable()`.
- Error/reset hooks: `ahci_imx_error_handler()` and `ahci_imx_softreset()`.
- DT tuning parser: `imx_ahci_parse_props()` converts board properties into `IOMUXC_GPR13` programming.

## Control Flow
Probe allocates `imx_ahci_priv`, resolves SoC type from `device_get_match_data()`, acquires mandatory clocks, and then branches by SoC family. For i.MX6Q/6QP it locates the `fsl,imx6q-iomuxc-gpr` regmap and derives PHY tuning bits from DT properties. For i.MX8QM it obtains three PHY handles: the SATA PHY plus two calibration PHYs.

After generic AHCI resources are acquired, probe enables the `sata` clock, optionally registers the i.MX53 thermal/hwmon surface, runs `imx_sata_enable()`, forces `HOST_CAP_SSS` and `HOST_PORTS_IMPL` port0 visibility, programs `TIMER1MS` from the AHB clock on pre-i.MX8QM parts, and activates the host with custom port ops. The error handler can permanently power down the link after the first failed detection when no drive is present and hotplug support is disabled. Suspend and resume just route through `imx_sata_disable()` and `imx_sata_enable()` around libata host PM.

## Dependencies
- Generic AHCI platform helpers and generic AHCI ops.
- Linux clock framework, generic PHY framework, regmap/syscon, GPIO/property helpers, hwmon, thermal framework, and device tree.
- SoC-specific GPR defines from `imx6q-iomuxc-gpr.h`.

## Integration Points
- Overrides `.host_stop`, `.error_handler`, and `.reset.softreset` while inheriting the standard AHCI data path.
- Exposes a hwmon/thermal integration path only for IMX53 when `CONFIG_HWMON` is enabled.
- Uses both generic AHCI MMIO and SoC-private GPR/PHY programming; the GPR tuning properties are an important board-integration contract.
- `no_device` and `hotplug` module-parameter behavior influence whether the link stays powered for later device insertion.

## Risks
- This file spans multiple SoC generations with substantially different power/PHY models; regressions are easy when touching shared helpers.
- The thermal sensor path does repeated low-level PHY register access and assumes the PHY CR protocol is stable.
- The no-device optimization can disable the link permanently until full reset unless `hotplug=1` is supplied; that is intentional but easy to misread as a bug.
- i.MX8QM enable flow depends on calibration PHYs being present and initialized in the right order before the SATA PHY.

## Test/Build Signals
- Registration signals are `module_platform_driver(imx_ahci_driver)` and `imx_ahci_of_match[]`.
- PM support is wired through `SIMPLE_DEV_PM_OPS(ahci_imx_pm_ops, ...)`.
- Conditional build/runtime signals include `CONFIG_HWMON` for the sensor path and the `hotplug` module parameter for no-device link behavior.
- Healthy runtime behavior includes successful GPR programming, PHY reset completion, optional hwmon registration, and correct recovery or shutdown when no disk is attached.
