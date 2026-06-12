# Research: sources/linux/drivers/mmc/host/sdhci-xenon.c

## Purpose
`sdhci-xenon.c` is the Marvell Xenon SDHC platform driver. It binds Xenon variants to the generic SDHCI platform layer, manages controller clocks and runtime PM, applies Xenon-specific SDHCI quirks, controls slot enablement and clock gating, replaces selected MMC host operations, delegates PHY handling to `sdhci-xenon-phy.c`, and implements probe/remove/suspend/resume for OF and ACPI platforms.

## Important APIs/data structures
The main private state is `struct xenon_priv` from `sdhci-xenon.h`, accessed through `sdhci_pltfm_priv()`. The SDHCI operation table `sdhci_xenon_ops` provides `voltage_switch`, `set_clock`, `set_power`, `set_bus_width`, `reset`, `set_uhs_signaling`, and `get_max_clock`. `xenon_replace_mmc_host_ops()` overrides MMC operations with `xenon_set_ios()`, `xenon_start_signal_voltage_switch()`, `xenon_init_card()`, `xenon_execute_tuning()`, and `xenon_enable_sdio_irq()`.

Important setup helpers include `xenon_enable_internal_clk()`, `xenon_set_sdclk_off_idle()`, `xenon_set_acg()`, `xenon_enable_sdhc()`, `xenon_disable_sdhc()`, `xenon_enable_sdhc_parallel_tran()`, `xenon_mask_cmd_conflict_err()`, `xenon_retune_setup()`, `xenon_reset_exit()`, `xenon_probe_params()`, `xenon_sdhc_prepare()`, and `xenon_sdhc_unprepare()`.

## Control flow
`xenon_probe()` allocates an SDHCI platform host with Xenon private storage, stores the matched hardware variant, replaces MMC host operations, prepares the OF core and optional AXI clocks, parses generic MMC properties, reads SDHCI properties, disables auto clock gating early, parses Xenon and PHY parameters, enables/prepares the SDHC slot, configures runtime PM autosuspend, and registers the SDHCI host. A special AC5 path may disable ADMA/64-bit DMA before registration and then set a 34-bit DMA mask afterward when needed.

Normal IOS changes enter `xenon_set_ios()`, which disables preset values for eMMC HS, HS200, and HS400 modes, calls generic `sdhci_set_ios()`, then calls `xenon_phy_adj()`. Voltage switching manually ensures the internal clock is stable, programs SoC pad voltage, and skips standard SDHCI voltage switching when `vqmmc` is unavailable. Tuning skips DDR modes and forces tuning mode 1 when necessary. Resets call generic `sdhci_reset()` and then restore Xenon retune, clock-gating, idle-clock, and command-conflict settings after full reset.

Remove disables runtime PM, unregisters the host, disables the SDHC slot, and turns off clocks. Runtime suspend suspends SDHCI, marks retuning when needed, disables the core clock, and clears the cached PHY clock. Runtime resume re-enables the clock, optionally re-prepares SDHC state after system suspend, and resumes SDHCI.

## Dependencies
The file depends on Linux ACPI, OF, clock, delay, runtime PM, DMA, memory-size, and platform-driver APIs. It uses the generic SDHCI platform layer through `sdhci-pltfm.h` and Xenon register/private definitions plus PHY entry points from `sdhci-xenon.h`.

## Integration points
OF compatibles cover Armada AP806, AP807, CP110, Armada 3700, and AC5 variants; ACPI IDs cover MRVL0002 through MRVL0004 when ACPI is enabled. Device properties include `marvell,xenon-sdhc-id` and `marvell,xenon-tun-count`, while PHY properties are delegated to `xenon_phy_parse_params()`. The driver integrates with SDHCI through `sdhci_xenon_ops`, with the MMC core through host-op replacement, with SDIO IRQ signaling through `XENON_SYS_CFG_INFO`, and with runtime PM autosuspend.

## Risks
Preset-value handling is deliberately overridden for several eMMC modes; regressions here can break HS/HS200/HS400 IOS transitions. The voltage-switch path assumes keeping the internal clock active is acceptable and skips the generic switch when `vqmmc` is absent. Retuning is forced to mode 1 despite possible hardware claims for other modes. AC5 DMA handling depends on total memory size and hardware address-width limits. Reset and runtime-resume paths must restore Xenon vendor registers that full reset clears.

## Test/build signals
Build with OF and ACPI match support, SDHCI platform support, and Xenon PHY support. Runtime signals include successful core/AXI clock enablement, valid SDHC ID bounds against `XENON_SYS_CFG_INFO`, successful host registration after `xenon_sdhc_prepare()`, stable voltage switching with PHY pad control, tuning completion in HS200/SDR104 but no tuning in DDR modes, SDIO async IRQ behavior when enabled/disabled, runtime autosuspend/resume without command errors, and system resume restoring SDHC state.
