# Research: sources/linux/drivers/mmc/host/sdhci-pci-gli.c

## Purpose
Genesys Logic PCI SDHCI fixups for GL9750, GL9755, GL9763E, and GL9767 controllers. The file implements vendor register programming for PLL/SSC clocks, UHS-I/UHS-II behavior, voltage switching, tuning, CQHCI integration, SD Express setup, MSI, and power-management workarounds.

## Important APIs/Data Structures
- Exported fixups: `sdhci_gl9750`, `sdhci_gl9755`, `sdhci_gl9763e`, and `sdhci_gl9767`.
- Ops tables: `sdhci_gl9750_ops`, `sdhci_gl9755_ops`, `sdhci_gl9763e_ops`, and `sdhci_gl9767_ops`.
- Clock helpers include `sdhci_gl9750_set_clock()`, `sdhci_gl9755_set_clock()`, `sdhci_gl9767_set_clock()`, and per-chip PLL/SSC helpers such as `gl9750_set_ssc_pll_205mhz()`, `gl9755_set_pll()`, and `gl9767_set_ssc()`.
- Probe hooks include `gli_probe_slot_gl9750()`, `gli_probe_slot_gl9755()`, `gli_probe_slot_gl9763e()`, and `gli_probe_slot_gl9767()`.
- GL9763E CQE support is provided by `gl9763e_add_host()`, `sdhci_gl9763e_cqhci_irq()`, `sdhci_gl9763e_cqe_pre_enable()`, `sdhci_gl9763e_cqe_enable()`, and `sdhci_gl9763e_cqe_post_disable()`.

## Control Flow
The generic SDHCI PCI driver selects a chip-specific `sdhci_pci_fixes` object and calls its probe-slot/add-host hooks. Slot probes enable MSI, program vendor PCI configuration and MMIO registers, advertise capabilities such as 8-bit eMMC, HS200/HS400, CQE, UHS-II, or SD Express, and install MMC host callbacks when needed. During operation, SDHCI core callbacks enter chip-specific clock, reset, voltage-switch, power, and IRQ hooks. GL9763E has a custom add-host sequence that sets up CQHCI before adding the SDHCI host. Suspend/resume paths reconfigure MSI, CQHCI state, low-power negotiation, and SDHCI runtime state.

## Dependencies
- Includes SDHCI PCI/core headers and uses PCI config-space accessors, MMC timing/capability flags, CQHCI helpers, and UHS-II helpers.
- Depends on generic helpers such as `sdhci_pci_enable_dma()`, `sdhci_pci_uhs2_add_host()`, `sdhci_pci_uhs2_remove_host()`, `sdhci_set_clock()`, `sdhci_reset()`, and `sdhci_and_cqhci_reset()`.
- Uses `pci_alloc_irq_vectors()` for MSI/MSI-X where supported.

## Integration Points
- `sdhci-pci.h` declares all four exported fixup objects for the central PCI ID table.
- UHS-II integration uses SDHCI UHS-II hooks for IRQ, timeout, register dump, add-host, remove-host, and pre-detect initialization.
- GL9763E integrates with CQHCI through `mmc->caps2`, `cqhci_suspend()`, `cqhci_resume()`, and a custom IRQ bridge.
- Voltage and power hooks interact with the MMC core's signal-voltage and card-power state transitions.

## Risks
- The file contains many revision-specific PCI and MMIO magic values; applying the wrong sequence to a device revision can break clocks, link power state, card detect, or UHS-II/SD Express mode transitions.
- MSI setup is repeated on resume; failure leaves the host on an unexpected IRQ path.
- GL9763E runtime/system PM must keep low-power negotiation, CQHCI state, and SDHCI state synchronized.
- Clock and reset hooks manipulate PLLs and card clocks directly, so timeout or tuning regressions may appear only at specific timings such as SDR104, HS200, HS400, or UHS-II.

## Test/Build Signals
- Build signals include successful compilation with PCI SDHCI, optional UHS2, PM, and CQHCI configurations.
- Runtime signals include probe logs, MSI allocation behavior, successful tuning at high-speed modes, CQE enable/disable stability for GL9763E, SD Express fallback/success paths for GL9767, and clean suspend/resume/runtime-PM cycles.
- Regression checks should cover removable SD, nonremovable eMMC, UHS-II cards where applicable, and command queue operation on GL9763E.
