# Research: sources/linux/drivers/mmc/host/sdhci-tegra.c

## Purpose
`sdhci-tegra.c` is the NVIDIA Tegra platform SDHCI host driver. It adapts the generic SDHCI platform layer to Tegra SDMMC controller generations, handling vendor registers, SoC-specific quirks, tap/trim tuning, pad voltage and drive calibration, CQHCI command queue support, runtime/system power management, and Tegra stream-ID programming.

## Important APIs/data structures
The central private state is `struct sdhci_tegra`, which stores SoC data, optional power GPIO, timeout clock, reset control, pinctrl states, pad autocalibration offsets, current/tuned clock state, CQE enablement, and stream ID. `struct sdhci_tegra_soc_data` binds an SDHCI platform-data table, DMA mask, `NVQUIRK_*` flags, and tap-delay limits to each compatible. `struct sdhci_tegra_autocal_offsets` stores pull-up/pull-down calibration values for 3.3 V, 1.8 V, SDR104, HS400, and timeout fallback paths.

Important operation tables include `tegra_sdhci_ops`, `tegra114_sdhci_ops`, `tegra210_sdhci_ops`, `tegra186_sdhci_ops`, and `sdhci_tegra_cqhci_ops`. Key callbacks are `tegra_sdhci_reset()`, `tegra_sdhci_set_clock()`, `tegra_sdhci_set_uhs_signaling()`, `tegra_sdhci_execute_tuning()`, `tegra_sdhci_execute_hw_tuning()`, `sdhci_tegra_start_signal_voltage_switch()`, `tegra_sdhci_request()`, `tegra_sdhci_set_timeout()`, and the CQE helpers `sdhci_tegra_cqe_enable()`, `tegra_cqhci_writel()`, and `sdhci_tegra_cqhci_irq()`.

## Control flow
Probe starts in `sdhci_tegra_probe()`: it obtains match data, allocates an SDHCI platform host with Tegra private storage, installs capability and host-op overrides, parses MMC and Tegra properties, acquires optional power GPIO, clocks, reset control, and OPP data, enables runtime PM, toggles reset, adds the host, and finally programs the stream ID when required. `sdhci_tegra_add_host()` either delegates to `sdhci_add_host()` or, when `supports-cqe` is present, enables v4 mode, sets up SDHCI, initializes a `cqhci_host`, and calls `__sdhci_add_host()`.

During normal operation, SDHCI callbacks repair or augment generic behavior. `tegra_sdhci_reset()` reprograms vendor capability bits, tap/trim defaults, SDR/DDR enablement, pad calibration flags, and DDR state after full reset. `tegra_sdhci_set_clock()` changes the OPP rate, adjusts `host->max_clk` for DDR timing, calls generic `sdhci_set_clock()`, and triggers pending pad autocalibration. `tegra_sdhci_set_uhs_signaling()` selects tuning iterations, DDR state, DQS trim, HS400 DLL calibration, and tap values before or after generic signaling setup. The request wrapper reruns pad autocalibration on a 100 ms interval before entering `sdhci_request()`.

Suspend and resume sequence through CQHCI, SDHCI, runtime PM, card-detect wake, and stream-ID reprogramming. Remove unregisters the host, asserts reset, suspends runtime PM, and disables the timeout clock.

## Dependencies
This file depends on the Linux clock, reset, regulator, GPIO descriptor, pinctrl, DMA, IOMMU, OPP, runtime PM, polling, and platform-driver APIs. It includes MMC host/card definitions, SDHCI platform support through `sdhci-pltfm.h`, CQHCI integration through `sdhci-cqhci.h` and `cqhci.h`, and Tegra SoC helper support from `<soc/tegra/common.h>`.

## Integration points
The OF match table binds `nvidia,tegra20-sdhci` through `nvidia,tegra234-sdhci` to SoC-specific data. The driver replaces selected `mmc_host_ops` entries for request handling, voltage switching, tuning, and HS400 enhanced strobe. It integrates with generic SDHCI through operation callbacks, with CQHCI through `mmc->cqe_private`, with device tree properties such as `supports-cqe`, `nvidia,default-tap`, `nvidia,default-trim`, `nvidia,dqs-trim`, and pad-autocal offsets, and with pinctrl states named `sdmmc-3v3`, `sdmmc-1v8`, `sdmmc-3v3-drv`, and `sdmmc-1v8-drv`.

## Risks
The driver is highly timing-sensitive: tap changes may require card-clock gating, tuning correction depends on hardware status words, and pad/DLL autocalibration uses short polling timeouts. Missing pinctrl or regulator data can silently reduce voltage-switch capability. CQE paths contain Tegra-specific ordering requirements around CQHCI halt/unhalt and SDHCI transfer-mode programming. `tegra_sdhci_writel()` masks timeout and CRC signal interrupts, so software timers and error recovery must remain correct. Long busy operations rely on toggling the Tegra erase-timeout-limit bit based on `busy_timeout`.

## Test/build signals
Build coverage should include Tegra20, Tegra30, Tegra114/124, Tegra210, Tegra186/194/234-compatible configurations with SDHCI platform and CQHCI enabled. Useful runtime signals include successful probe after reset and clock enablement, advertised UHS modes matching pad/regulator availability, tuning completion with sane tap values, successful SDR104/HS200/HS400 and DDR mode transitions, pad autocalibration without timeout logs, CQE enable/disable and suspend/resume without command/data errors, and stream-ID programming on Tegra234-class data.
