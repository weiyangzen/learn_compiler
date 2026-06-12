# Research: sources/linux/drivers/mmc/host/sdhci-pxav2.c

## Purpose
Marvell PXA v1/v2 platform SDHCI glue. It applies PXA-specific reset, clock-gating, bus-width, SDIO erratum, pinctrl, platform-data, and device-tree handling on top of the generic SDHCI platform helper.

## Important APIs/Data Structures
- `struct sdhci_pxav2_host` stores a deferred SDIO request and optional pinctrl states for the PXA168 SDIO workaround.
- `pxav2_reset()` wraps `sdhci_reset()` and reprograms clock delay and clock-gating registers after full reset.
- `pxav1_irq()` and `pxav1_request_done()` implement the SDIO dummy-CMD0 workaround.
- `pxav2_mmc_set_bus_width()` updates both SDHCI host control and the Marvell `SD_CE_ATA_2` width/card bits.
- `struct sdhci_pxa_variant` selects ops and extra quirks for PXA v1 versus v2.
- `sdhci_pxav2_probe()` initializes clocks, quirks, platform data, optional pinctrl, and registers the host.

## Control Flow
Probe allocates a platform SDHCI host with private PXA state, enables the `io` or default clock and optional `core` clock, sets baseline quirks, and selects a variant from device-tree match data or defaults to v2. Platform data or parsed OF data adds non-removable, 8-bit, quirk, host-capability, and PM-capability settings. Optional pinctrl states are recorded for the SDIO workaround. The host is then registered with `sdhci_add_host()`. On affected PXA v1 SDIO requests, completion is delayed while the driver resets the data port, switches CMD pin state, sends a dummy CMD0, then finishes the original request from the IRQ hook.

## Dependencies
- Uses `sdhci-pltfm.h`, PXA SDHCI platform data, clock, MMC SDIO/MMC command constants, OF matching, and pinctrl.
- Depends on generic SDHCI platform PM ops for the platform driver.
- Uses optional device-tree compatibles `mrvl,pxav1-mmc` and `mrvl,pxav2-mmc`.

## Integration Points
- Registered as platform driver `sdhci-pxav2`.
- Integrates with legacy platform data through `struct sdhci_pxa_platdata` and with OF through `pxav2_get_mmc_pdata()`.
- `sdhci_pltfm_remove()` and `sdhci_pltfm_pmops` provide remove and sleep PM behavior.

## Risks
- The SDIO workaround depends on command IRQ sequencing and pinctrl state availability; missing pin states reduce the workaround to only register operations.
- Clock-gating behavior changes after every full reset and depends on platform flags.
- OF parsing creates new platform-data-like state only when a match variant exists, so legacy and DT paths are different.
- Returning directly on some probe errors relies on devm cleanup for allocated host/resources.

## Test/Build Signals
- Build signals include successful compilation with PXA platform data, OF optional code, and pinctrl APIs.
- Runtime tests should include PXA v1 SDIO direct/extended commands, 4-bit and 8-bit bus selection, clock-delay platform data, and suspend/resume through `sdhci_pltfm_pmops`.
- Device-tree probes should verify non-removable, bus-width, and `mrvl,clk-delay-cycles` behavior.
