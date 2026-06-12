# Research: sources/linux/drivers/mmc/host/sdhci-pxav3.c

## Purpose
Marvell PXA v3 and Armada 38x platform SDHCI glue. It adds MBus window setup, Armada capability errata, clock and pinctrl management, UHS signaling fixes, regulator-aware power control, 74-clock initialization, and runtime PM around the generic SDHCI platform helper.

## Important APIs/Data Structures
- `struct sdhci_pxa` stores core/io clocks, current power mode, optional Armada SDIO3 configuration register, and pinctrl states.
- `mv_conf_mbus_windows()` programs SDHCI MBus address windows from DRAM target information.
- `armada_38x_quirks()` adjusts capabilities and maps `conf-sdio3` for Armada errata.
- `pxav3_set_uhs_signaling()` programs SDHCI UHS mode bits and Armada SDIO3 clock inversion/feed-back settings.
- `pxav3_set_power()` uses `sdhci_set_power_noreg()` plus `mmc_regulator_set_ocr()`.
- `pxav3_set_clock()` switches pinctrl state based on whether the clock is below 100 MHz before calling `sdhci_set_clock()`.
- PM hooks implement both system sleep and runtime suspend/resume.

## Control Flow
Probe initializes a platform host with PXA v3 quirks and ops, enables the I/O clock and optional core clock, advertises busy-response and 1.8 V DDR capabilities, applies Armada 38x fixups and MBus windows when matched, then parses OF or legacy platform data. It records optional default/UHS pin states, enables runtime PM with autosuspend, adds the host, enables wakeup for SDIO IRQ if requested, and releases the runtime PM reference. Runtime suspend suspends SDHCI, marks retune when needed, and disables clocks; runtime resume enables clocks and resumes SDHCI.

## Dependencies
- Depends on `sdhci-pltfm.h`, PXA platform data, OF matching, pinctrl, runtime PM, regulators through MMC core power paths, and Marvell MBus APIs.
- Uses `HZ_PER_MHZ` from units headers for the pinctrl threshold.
- Armada-specific behavior depends on optional named resources `conf-sdio3` and MBus register resource 1.

## Integration Points
- Platform driver name is `sdhci-pxav3`; OF compatibles include `mrvl,pxav3-mmc` and `marvell,armada-380-sdhci`.
- Integrates with generic SDHCI through `sdhci_pxav3_pdata` and `pxav3_sdhci_ops`.
- Uses `sdhci_get_of_property()` so common SDHCI platform properties can modify host quirks.
- Wakeup integration is enabled when `MMC_PM_WAKE_SDIO_IRQ` is present.

## Risks
- Probe calls `clk_prepare_enable()` without checking return values for some clocks, so clock framework failures may surface later.
- Armada capability rewriting depends on correct DT properties and the presence of `conf-sdio3`; missing resources disable SDR50/DDR50.
- MBus programming directly maps and writes a second register resource and can break DMA if the DRAM window data is wrong.
- Runtime PM state must remain balanced around host add/remove and system sleep.

## Test/Build Signals
- Build signals include Marvell MBus API availability and successful OF/legacy platform builds.
- Runtime validation should cover Armada 38x capability masks, high-speed UHS signaling, pinctrl switching above/below 100 MHz, regulator OCR changes, and 74-clock power-up behavior.
- PM testing should include autosuspend, system suspend/resume, SDIO wake, and card access after resume.
