# Research: sources/linux/drivers/mmc/host/sdhci-pci-dwc-mshc.c

## Purpose
PCI SDHCI fixup for the Synopsys DWC_MSHC controller. It supplies a small vendor-specific `sdhci_ops` table that overrides clock programming while relying on the shared SDHCI PCI core for DMA, reset, bus width, and UHS signaling.

## Important APIs/Data Structures
- `sdhci_snps_set_clock()` disables Synopsys software RX tuning and either delegates low clocks to `sdhci_set_clock()` or directly programs MMCM registers for 100 MHz and 200 MHz operation.
- `sdhci_snps_ops` wires the Synopsys clock hook plus generic SDHCI/PCI callbacks.
- `sdhci_snps` is the exported `struct sdhci_pci_fixes` object consumed by the PCI core device table.
- Vendor register constants include `SDHCI_VENDOR_PTR_R`, `SDHC_GPIO_OUT`, `SDHC_AT_CTRL_R`, and the MMCM divisor/feedback registers.

## Control Flow
The PCI core selects `sdhci_snps` for the Synopsys device ID declared elsewhere. During host operation, SDHCI core clock changes enter `sdhci_snps_set_clock()`. The hook reads the vendor register base pointer, clears `SDHC_SW_TUNE_EN`, then for clocks at or below 52 MHz uses the standard SDHCI clock path. For higher clocks it asserts the MMCM reset bit, writes the 100 MHz or 200 MHz MMCM divisor/feedback values, deasserts reset, and enables internal/card clock bits in `SDHCI_CLOCK_CONTROL`.

## Dependencies
- Includes only `sdhci.h` and `sdhci-pci.h`.
- Depends on SDHCI core register helpers such as `sdhci_readl()`, `sdhci_writel()`, and `sdhci_set_clock()`.
- Integrates through the PCI fixup contract in `struct sdhci_pci_fixes`.

## Integration Points
- `sdhci_snps` is declared `extern` in `sdhci-pci.h` and is expected to be referenced from the PCI ID/fixup table in the core PCI SDHCI driver.
- The clock hook must cooperate with the generic SDHCI core's `host->clock` tracking and with SDHCI command/data paths that assume `SDHCI_CLOCK_CONTROL` is correctly programmed.

## Risks
- The high-speed path bypasses `sdhci_set_clock()` and writes fixed MMCM values; unsupported clock requests above 52 MHz are effectively treated as 200 MHz.
- Incorrect vendor pointer handling would offset the tuning and GPIO register accesses into the wrong register space.
- Clearing software tuning on every clock change can interact badly with hardware revisions that still need software-managed RX tuning.

## Test/Build Signals
- Build coverage requires this file to compile with the PCI SDHCI core and resolve `sdhci_snps`.
- Runtime signals are successful card initialization at <=52 MHz and high-speed operation at 100/200 MHz without clock-stability or tuning failures.
- Useful diagnostics are SDHCI clock-control state and any command timeout or CRC failures after switching to high-speed clocks.
