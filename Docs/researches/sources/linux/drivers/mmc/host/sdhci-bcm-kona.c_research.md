# Research: sources/linux/drivers/mmc/host/sdhci-bcm-kona.c

## Purpose
`sdhci-bcm-kona.c` is the SDHCI platform driver for Broadcom Kona SD host controllers. It wraps the generic SDHCI platform layer with Kona-specific core reset, clock/interrupt enablement, card-detect emulation, and GPIO-backed removable-card handling.

## Important APIs and Data Structures
- `struct sdhci_bcm_kona_dev` contains `write_lock`, used to serialize delayed back-to-back writes to Kona core registers.
- Kona-specific registers include `KONA_SDHOST_CORECTRL`, `CORESTAT`, `COREIMR`, and bit fields for host reset, enable, card-detect, write-protect, and interrupt propagation.
- `sdhci_bcm_kona_ops` supplies SDHCI ops for clock, timeout clock, init clocks, bus width, reset, UHS signaling, and `card_event`.
- `sdhci_pltfm_data_kona` sets required quirks such as broken timeout, 32-bit DMA sizes, forced block size, and broken clock-base capability.

## Control Flow
Probe initializes an SDHCI platform host with Kona private data, parses devicetree MMC properties, requires `mmc->f_max`, gets and programs the core clock to that max frequency, enables the clock, marks non-removable devices as broken card-detect, resets the top-level Kona core, enables core interrupt and AHB clock gating, and registers the host with `sdhci_add_host`.

Card-detect is emulated because GPIO supplies the physical card state while the Broadcom IP expects `CORESTAT` bit 0 to drive the SDHCI card-detect interrupt path. `sdhci_bcm_kona_card_event` reads the MMC GPIO CD state and calls `sdhci_bcm_kona_sd_card_emulate`, which updates `CORESTAT` and mirrors GPIO write-protect if available. Non-removable devices emulate insertion immediately after host registration.

## Dependencies
The driver depends on `sdhci-pltfm.h`, `sdhci.h`, MMC OF parsing, GPIO CD/WP helpers, Linux clock APIs, and devicetree compatible matching. It relies on generic `sdhci_pltfm_pmops` for power management.

## Integration Points
- OF compatibles are `"brcm,kona-sdhci"` and deprecated `"bcm,kona-sdhci"`.
- `mmc_of_parse` supplies max frequency, bus width, card-detect GPIO, write-protect GPIO, and non-removable state.
- Generic SDHCI integration is through `sdhci_pltfm_init`, `sdhci_add_host`, `sdhci_pltfm_remove`, and `sdhci_pltfm_pmops`.

## Risks
- The hardware requires delays between certain back-to-back register writes; missing the `usleep_range`/`udelay` sequencing can make reset or card-detect emulation unreliable.
- Probe fails if `f_max` is absent, so devicetree bindings must provide a usable max frequency.
- Card-detect emulation depends on edge-triggered GPIO behavior and initial GPIO sampling; missed GPIO events could leave `CORESTAT` stale.
- Non-removable devices use broken-card-detection quirk and forced insertion, so incorrect DT removability causes persistent false presence.

## Test and Build Signals
- Build signal is successful compilation with Broadcom Kona SDHCI, MMC, OF, GPIO, and clock support.
- Runtime signals include successful clock rate programming, core reset completion within 100 ms, `sdhci_add_host`, initial card emulation, GPIO card insert/remove propagation to SDHCI, and suspend/resume through platform PM ops.
- Hardware tests should include removable card insertion/removal, write-protect GPIO reflection, non-removable eMMC boot, and low clock conditions that stress delayed register writes.
