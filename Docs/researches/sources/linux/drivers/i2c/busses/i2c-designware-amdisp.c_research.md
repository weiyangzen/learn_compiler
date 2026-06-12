# Research: sources/linux/drivers/i2c/busses/i2c-designware-amdisp.c

## Purpose
This platform driver adapts the shared Synopsys DesignWare I2C core for the AMD ISP I2C controller. It uses polling mode because the ISP I2C block has no IRQ connection and integrates the controller with AMD ISP power-domain behavior.

## Important APIs/Data Structures
It allocates and fills `struct dw_i2c_dev`, sets `ACCESS_POLLING`, maps one MMIO resource, supplies `amd_isp_dw_i2c_get_clk_rate()` returning a fixed 100 MHz input clock in kHz, and delegates core setup to `i2c_dw_fw_parse_and_configure()`, `i2c_dw_configure()`, `i2c_dw_probe()`, `i2c_dw_disable()`, and `i2c_dw_init()`.

## Control Flow
`amd_isp_dw_i2c_plat_probe()` allocates the DesignWare state, sets the platform device name, maps registers, parses firmware timings, configures master/slave capability via the common helper, initializes adapter ownership/name/ACPI/OF metadata, enables async suspend, resumes the generic power domain, probes the shared DesignWare adapter, suspends the domain again, marks runtime PM suspended, and enables runtime PM. Remove resumes runtime PM, unregisters the adapter, disables the controller, releases runtime PM, and disables PM.

## Dependencies
The file depends on DesignWare I2C core/common/master modules, platform device resources, runtime PM, generic PM domains, and AMD ISP misc definitions for `AMDISP_I2C_ADAP_NAME`. It imports `I2C_DW` and `I2C_DW_COMMON` namespaces.

## Integration Points
It registers as platform driver `amd_isp_i2c_designware` with matching module alias. Adapter ACPI companion and OF node are copied from the platform device. Power sequencing is through `dev_pm_genpd_resume()`/`dev_pm_genpd_suspend()` during probe and runtime/system PM callbacks thereafter.

## Risks
Polling mode means transfer latency and timeout behavior depend on the shared DesignWare polling path rather than hardware IRQs. The fixed 100 MHz clock must match hardware integration. Probe temporarily resumes the power domain and then leaves the device runtime-suspended, so ordering errors can strand the block powered down or leave the adapter active during suspend.

## Test/Build Signals
Build requires AMD ISP headers and the DesignWare I2C core. Runtime signals include successful MMIO mapping, firmware timing validation, adapter registration with the AMD ISP adapter name, polling transfers, and clean runtime/system suspend and resume.
