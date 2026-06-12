# Research: sources/linux/include/soc/tegra/pmc.h

## Purpose

This header exposes the public Tegra Power Management Controller interface for CPU power state, legacy and device-scoped powergates, I/O pad power, suspend-mode programming, and core-domain synchronization state.

## Important APIs/data structures

- CPU helpers: `tegra_pmc_cpu_is_powered()`, `tegra_pmc_cpu_power_on()`, and `tegra_pmc_cpu_remove_clamping()`.
- Powergate IDs: `TEGRA_POWERGATE_*` constants for CPU, graphics, video, PCIe, SATA, display, XUSB, VIC, audio, and related partitions, with `TEGRA_POWERGATE_MAX`.
- `enum tegra_io_pad`: I/O pad group identifiers for audio, camera, CSI, debug, display, eMMC/SDMMC, PCIe, SPI, UART, USB, UFS, AO/HV, and other pad rails.
- Device-scoped PMC APIs: `devm_tegra_pmc_get()`, `tegra_pmc_powergate_power_on/off()`, `tegra_pmc_powergate_remove_clamping()`, `tegra_pmc_powergate_sequence_power_up()`, and `tegra_pmc_io_pad_power_enable/disable()`.
- Legacy global APIs: `tegra_powergate_power_on/off()`, `tegra_powergate_remove_clamping()`, `tegra_powergate_sequence_power_up()`, and `tegra_io_pad_power_enable/disable()`.
- Suspend/core-domain APIs: `tegra_pmc_set_suspend_mode()`, `tegra_pmc_enter_suspend_mode()`, `tegra_pmc_get_suspend_mode()`, and `tegra_pmc_core_domain_state_synced()`.

## Control flow

Drivers can obtain a PMC handle and explicitly power partitions on or off, remove clamps, or run the common sequence-power-up flow. That sequence expects the clock disabled on entry, coordinates reset and powergate state, and returns with the clock enabled. I/O pad APIs enable or disable pad power for voltage and deep-power-down control. Suspend code sets or enters a Tegra suspend mode through the PMC and can query the currently selected mode when sleep support is enabled.

## Dependencies

The header includes Linux reboot declarations and `soc/tegra/pm.h`, and forward-declares clocks, reset controls, and `struct tegra_pmc`. Real APIs are controlled by `CONFIG_SOC_TEGRA_PMC`, while `tegra_pmc_get_suspend_mode()` additionally depends on `CONFIG_PM_SLEEP`. Disabled stubs return `-ENOSYS`, `false`, `TEGRA_SUSPEND_NONE`, or no-op.

## Integration points

The implementation is the Tegra PMC driver. Consumers include platform drivers needing power partition sequencing, I/O pad low-power control, CPU bring-up paths, suspend/resume code, regulator/core-domain coupling, and older code using legacy global powergate APIs. Device-tree generic power domains may coexist with these public APIs, so ownership matters.

## Risks

Powergate IDs and I/O pad enum values are hardware-facing contracts and must match PMC SoC tables. Mixing legacy powergate APIs with genpd-managed domains can create double ownership if the implementation does not reserve domains correctly. The sequence-power-up clock pre/postcondition is easy to violate. Stub returns must be checked, especially in shared drivers where missing PMC support may otherwise look like a hardware failure.

## Test/build signals

Build signals include `CONFIG_SOC_TEGRA_PMC` and non-PMC configs, plus PM sleep combinations. Runtime signals include successful power-domain attachment, working partition power-up/down, clamp removal without timeouts, I/O pad power transitions, correct suspend-mode reporting, and expected `tegra_pmc_core_domain_state_synced()` behavior after core-domain synchronization.
