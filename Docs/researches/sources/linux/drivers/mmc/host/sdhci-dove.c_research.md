# Research: sources/linux/drivers/mmc/host/sdhci-dove.c

## Purpose
`sdhci-dove.c` is the SDHCI platform driver for Marvell Dove SoCs. It is a compact wrapper around `sdhci-pltfm` that masks missing or unsupported registers/capabilities and applies Dove-specific SDHCI quirks.

## Important APIs and Data Structures
- `sdhci_dove_readw` returns zero for `SDHCI_HOST_VERSION` and `SDHCI_SLOT_INT_STATUS`, which the hardware does not implement.
- `sdhci_dove_readl` masks `SDHCI_CAN_VDD_300` out of `SDHCI_CAPABILITIES`.
- `sdhci_dove_ops` supplies custom read accessors plus generic clock, bus-width, reset, and UHS signaling handlers.
- `sdhci_dove_pdata` applies quirks for no simultaneous VDD/power, no busy IRQ, broken timeout value, forced DMA, and no high-speed bit.

## Control Flow
Probe initializes an SDHCI platform host with Dove platform data, obtains/enables the optional platform clock via `devm_clk_get_enabled`, parses MMC devicetree properties with `mmc_of_parse`, and registers the host with `sdhci_add_host`. Remove and PM are delegated to generic SDHCI platform helpers.

## Dependencies
The file depends on `sdhci-pltfm.h`, Linux clock APIs, OF matching, MMIO accessors, and the MMC/SDHCI core. It does not define private host data.

## Integration Points
- OF compatible is `"marvell,dove-sdhci"`.
- Generic integration is through `sdhci_pltfm_init`, `mmc_of_parse`, `sdhci_add_host`, `sdhci_pltfm_remove`, and `sdhci_pltfm_pmops`.
- The enabled clock is stored in `struct sdhci_pltfm_host`.

## Risks
- The driver does not check `devm_clk_get_enabled` with `IS_ERR`, so an error pointer can be stored in `pltfm_host->clk`; this mirrors the source behavior and may depend on clock framework expectations for this platform.
- Capability masking is narrow; any additional undocumented missing capabilities would need similar accessor filtering.
- Returning zero for host version may make the generic core rely entirely on quirks and defaults.

## Test and Build Signals
- Build coverage requires Marvell Dove SDHCI, SDHCI platform, OF, and clock support.
- Runtime signals include successful OF probe, host registration, correct omission of 3.0 V capability, and working transfers despite absent version/slot interrupt registers.
- Basic tests should cover clock enable, devicetree bus-width parsing, DMA transfers, busy-command behavior, and suspend/resume through platform PM ops.
