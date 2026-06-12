# Research: sources/linux/drivers/mmc/host/sdhci-of-sparx5.c

## Purpose

This file implements the Microchip Sparx5 SDHCI Open Firmware driver. It adapts a DesignWare-derived SDHCI controller to the platform by handling a CPU syscon delay setting, ACP cacheability attributes, eMMC mode/reset bits, and the controller's 128 MB ADMA boundary limitation.

## Important APIs/Data Structures

- `struct sdhci_sparx5_data` stores the SDHCI host pointer, CPU syscon regmap, and optional clock delay value.
- `sdhci_sparx5_adma_write_desc()` splits ADMA descriptors that cross a 128 MB address boundary.
- `sparx5_set_cacheable()` updates ACP caching attributes in `CPU_REGS_PROC_CTRL`.
- `sparx5_set_delay()` programs `MSHC_DLY_CC` in the CPU syscon.
- `sdhci_sparx5_set_emmc()` and `sdhci_sparx5_reset_emmc()` manage controller eMMC mode and card reset bits.
- `sdhci_sparx5_ops` provides generic clock/bus/signaling operations plus Sparx5 reset and ADMA hooks.

## Control Flow

`sdhci_sparx5_probe()` allocates a platform host with Sparx5 data, expands the ADMA table count for boundary splitting, enables the `"core"` clock, optionally reads `microchip,clock-delay`, parses SDHCI and MMC OF properties, and obtains the CPU syscon regmap compatible with `"microchip,sparx5-cpu-syscon"`.

If a valid clock delay is provided, probe programs it into the syscon. If the card is non-removable, it performs an eMMC hardware reset, marks the controller as eMMC, and disables SD/SDIO capabilities. It then registers the host. After registration, if DMA is active and coherent DMA declaration support is enabled, the driver forces ACP cacheability configuration for DMA.

The reset callback delegates to generic `sdhci_reset()` and then reasserts the eMMC mode bit for non-removable devices so reset does not lose that state.

## Dependencies

The driver depends on `sdhci-pltfm`, OF, the common clock framework, syscon/regmap, DMA mask helpers, and optional `CONFIG_DMA_DECLARE_COHERENT`. It uses common SDHCI and MMC helpers for card-removability tests, ADMA descriptor writing, and platform PM through `sdhci_pltfm_pmops`.

## Integration Points

The OF compatible is `"microchip,dw-sparx5-sdhci"`. The board must provide a `"core"` clock and the CPU syscon compatible string. Optional `microchip,clock-delay` tunes clock delay within the 1..15 hardware range. Non-removable device-tree properties alter runtime behavior by selecting eMMC mode and masking SD/SDIO support.

## Risks

The code initializes `delay_clock` as part of zeroed private data, so the `>= 0` test means a missing `microchip,clock-delay` property still applies delay value 0. That may be intentional but is worth checking against binding expectations. ACP cacheability changes are global syscon writes and can affect DMA coherency assumptions. eMMC reset and mode setting depend on `mmc_card_is_removable()` before card registration, so board descriptions must be accurate. The ADMA split path needs boundary-heavy DMA testing.

## Test/Build Signals

Build coverage requires MMC SDHCI platform, OF, clocks, regmap/syscon, DMA helpers, and Sparx5 device-tree bindings. Runtime signals include successful syscon lookup, correct delay programming, eMMC reset timing, stable non-removable eMMC enumeration, SD/SDIO masking for eMMC nodes, DMA transfers crossing 128 MB boundaries, and clean suspend/resume via generic platform PM.
