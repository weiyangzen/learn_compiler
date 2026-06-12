# Research: sources/linux/drivers/mmc/host/sdhci-xenon-phy.c

## Purpose
`sdhci-xenon-phy.c` implements PHY setup and adjustment for Marvell Xenon SDHC controllers. It supports eMMC PHY 5.0 and 5.1 register layouts, SoC pad-voltage control, PHY initialization, DLL enablement, HS200/SDR104 tuning preparation, HS400 strobe setup, slow-mode handling, and device-tree parsing of board-specific PHY parameters.

## Important APIs/data structures
The file exports `xenon_phy_adj()`, `xenon_phy_parse_params()`, and `xenon_soc_pad_ctrl()` to the main Xenon driver. `struct xenon_emmc_phy_regs` abstracts differing PHY 5.0/5.1 register offsets and DLL update bits. `struct xenon_emmc_phy_params` stores `slow_mode`, ZNR/ZPR pad values, tuning-success count, tuning-step divider, and `struct soc_pad_ctrl`. `struct soc_pad_ctrl` contains an optional mapped SoC pad-control register, pad type, and SoC-specific setter.

Important helpers include `xenon_emmc_phy_init()`, `xenon_emmc_phy_enable_dll()`, `xenon_emmc_phy_config_tuning()`, `xenon_emmc_phy_strobe_delay_adj()`, `xenon_emmc_phy_slow_mode()`, `xenon_emmc_phy_set()`, `xenon_hs_delay_adj()`, and `xenon_add_phy()`.

## Control flow
`xenon_phy_parse_params()` chooses a PHY type from `marvell,xenon-phy-type` or defaults to eMMC 5.1, allocates parameter storage, assigns the matching register table, and parses board settings. For Armada 3700, `get_dt_pad_ctrl_data()` maps the second resource and reads `marvell,pad-type` so voltage switching can write the SoC pad-control register.

`xenon_phy_adj()` is called after IOS changes. It returns early if the clock is off or if clock, bus width, and timing are unchanged. Otherwise it calls `xenon_emmc_phy_set()` to update PHY pad, slow-mode, SDIO mode, ZNR/ZPR, DDR/async settings, strobe state, and then reinitializes the PHY. For high-speed modes above the default 400 kHz clock, `xenon_hs_delay_adj()` either enables HS400 strobe handling, configures DLL-backed tuning for HS200/SDR104, or warns once for DDR modes where fixed delay scanning is not implemented.

## Dependencies
This file depends on Linux allocation, delay, polling, ktime, and OF address APIs. It uses generic SDHCI accessors through `sdhci-pltfm.h`, Xenon private state and public prototypes from `sdhci-xenon.h`, and MMC timing/card-type constants. It expects the main Xenon driver to maintain `struct xenon_priv` fields such as current clock, bus width, timing, card type, PHY type, and hardware variant.

## Integration points
The main integration is from `xenon_set_ios()` in `sdhci-xenon.c`, which calls `xenon_phy_adj()` after generic SDHCI IOS programming. Voltage switching calls `xenon_soc_pad_ctrl()`. Probe calls `xenon_phy_parse_params()` through `xenon_probe_params()`. Device-tree properties consumed here include `marvell,xenon-phy-type`, `marvell,xenon-phy-slow-mode`, `marvell,xenon-phy-znr`, `marvell,xenon-phy-zpr`, `marvell,xenon-phy-nr-success-tun`, `marvell,xenon-phy-tun-step-divider`, and Armada 3700 pad-type data.

## Risks
PHY initialization timing is computed from register fields and `host->clock`; bad clock state or bad register values can lead to long polling or timeout logs. DLL enablement requires clocks above 52 MHz and waits for lock, so HS200/SDR104/HS400 transitions can fail if the clock is unstable. The tuning-step divider comes from device properties and is used as a divisor without an explicit zero guard in the shown code path. DDR modes intentionally avoid scanning the sampling delay line and warn that timing issues may occur. Armada 3700 pad control depends on the expected second register resource and supported pad-type strings.

## Test/build signals
Build with the Xenon host driver and both OF and non-OF property paths. Runtime signals include successful PHY type selection, absence of internal-clock and PHY-init timeout messages, correct voltage pad writes during signal-voltage changes, HS200/SDR104 tuning setup with bounded tuning steps, HS400 data/enhanced strobe enablement only at valid clocks, slow-mode transitions for low-speed SDIO or configured boards, and stable operation across repeated `set_ios()` clock/timing changes.
