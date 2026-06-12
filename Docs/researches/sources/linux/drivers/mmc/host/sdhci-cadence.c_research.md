# Research: sources/linux/drivers/mmc/host/sdhci-cadence.c

## Purpose
`sdhci-cadence.c` supports Cadence SD4HC SD/SDIO/eMMC controllers. It bridges Cadence Host Register Set (HRS) vendor registers and the SDHCI-compatible Slot Register Set (SRS), initializes PHY delay parameters from devicetree, implements Cadence tuning and eMMC mode selection, and handles variant-specific behavior for UniPhier, Pensando Elba, and Mobileye EyeQ.

## Important APIs and Data Structures
- `struct sdhci_cdns_priv` stores HRS base, optional Elba write-control address, write lock, enhanced-strobe state, variant write callback, optional reset control, and parsed PHY parameters.
- `struct sdhci_cdns_phy_param` and `sdhci_cdns_phy_cfgs` map devicetree delay properties to Cadence PHY register addresses.
- `struct sdhci_cdns_drv_data` carries optional variant initialization and `sdhci_pltfm_data`.
- `sdhci_cdns_ops` provides clock, timeout clock, bus width, reset, platform tuning, and UHS/eMMC signaling.
- `sdhci_elba_ops` overrides byte/word/long writes so Pensando Elba can program byte-lane enables before MMIO writes.

## Control Flow
Probe enables the controller clock, selects variant data from OF, counts PHY properties to size private storage, initializes an SDHCI platform host, stores the HRS base, shifts `host->ioaddr` by `SDHCI_CDNS_SRS_BASE` to point SDHCI core at the SRS window, installs HS400 enhanced-strobe callback, runs variant init, enables SDHCI v4 mode, reads forced SDHCI 4.00 capabilities, parses DT properties, parses and writes PHY delays through HRS04, optionally gets an eMMC reset controller, and registers the host.

Tuning uses a Cadence-specific software scan over tune values 0-39. Each candidate is written through HRS06 with a double tune request workaround, then `mmc_send_tuning` tests it. The driver chooses the midpoint of the longest passing streak and, for HS200, optionally tunes read block gap by trying HRS38 values with `mmc_read_tuning`.

Signaling maps MMC timings to Cadence HRS06 eMMC modes for eMMC, while SD timings fall back to `sdhci_set_uhs_signaling`. HS400 enhanced strobe switches between HS400 and HS400ES mode when the MMC core toggles `ios->enhanced_strobe`.

## Dependencies
The driver depends on `sdhci-pltfm.h`, OF properties, clocks, reset controls, bitfield helpers, and iopoll. It also depends on MMC core tuning helpers (`mmc_send_tuning`, `mmc_read_tuning`) and SDHCI v4 capability handling.

## Integration Points
- OF compatibles are `"socionext,uniphier-sd4hc"`, `"amd,pensando-elba-sd4hc"`, `"mobileye,eyeq-sd4hc"`, and `"cdns,sd4hc"`.
- Devicetree PHY delay properties such as `cdns,phy-input-delay-sd-highspeed`, `cdns,phy-dll-delay-sdclk`, and `cdns,phy-dll-delay-strobe` are parsed into HRS04 writes.
- Optional hardware reset is exposed through `host->mmc_host_ops.card_hw_reset` when `MMC_CAP_HW_RESET` and a reset control are present.
- PM uses `sdhci_pltfm_suspend` and a custom resume that reenables clocks, reinitializes PHY registers, and resumes SDHCI.

## Risks
- The driver changes `host->ioaddr` after saving `hrs_addr`; code must use the right base for HRS versus SDHCI SRS registers.
- HRS04 PHY writes rely on tight ACK polling with 10 us timeouts; bad clocks or variant write handling can make probe/resume fail.
- Tuning assumes 0-39 is the safe tuning range and chooses a midpoint; hardware with different valid ranges may underperform.
- Elba write byte-lane enabling is protected by a spinlock; missing it for any write path would corrupt partial register writes.
- Resume must reapply PHY delay programming before SDHCI resume or high-speed modes can be unstable.

## Test and Build Signals
- Build coverage requires Cadence SDHCI, SDHCI platform, OF, clocks, and reset framework.
- Runtime signals include successful HRS/SRS mapping, PHY delay programming, variant initialization for Elba byte-lane control, HS200/SDR104 tuning, HS400 enhanced-strobe transitions, optional eMMC reset, and suspend/resume with PHY reinit.
- Variant tests should include default Cadence, UniPhier/EyeQ broken-preset behavior, and Pensando Elba partial-width register writes.
