# Research: sources/linux/drivers/mmc/host/sdhci-pci-o2micro.c

## Purpose
O2Micro/BayHub PCI SDHCI fixup driver. It programs vendor PCI configuration registers, handles PLL/DLL clock recovery, custom tuning, SD Express mode entry for GG8 devices, card-detect stabilization, MSI, and chip-specific capability quirks.

## Important APIs/Data Structures
- `struct o2_host` stores per-slot DLL adjustment state.
- `sdhci_o2_get_cd()` provides a card-detect callback that first ensures the internal PLL is stable and debounced.
- `sdhci_o2_execute_tuning()` implements O2-specific hardware tuning and DLL recovery for HS200, SDR104, and SDR50.
- `sdhci_pci_o2_set_clock()` programs base clock DMDN values, resets DLL clock source selection, and enables SDHCI clocks.
- `sdhci_pci_o2_init_sd_express()` switches GG8 hardware into PCIe/SD Express mode or falls back to legacy timing.
- `sdhci_pci_o2_probe()` and `sdhci_pci_o2_probe_slot()` perform device-wide and slot-level vendor setup.
- `sdhci_o2` is the exported `struct sdhci_pci_fixes`.

## Control Flow
The PCI core calls `sdhci_pci_o2_probe()` before host setup to unlock write-protected vendor registers and apply device-ID-specific initialization. Slot probe initializes DLL recovery state, advertises 8-bit/eMMC/SD Express capabilities as appropriate, enables MSI, and installs tuning/card-detect callbacks. At runtime, the clock hook disables the SDHCI clock, selects a vendor PLL base clock, locks write protection again, calculates the SDHCI divisor, and waits for PLL/card-detect stability. Tuning forces L0, validates DLL lock, optionally runs DLL recovery by iterating DMDN values, temporarily downgrades 8-bit eMMC tuning to 4-bit, runs hardware tuning, and restores state.

## Dependencies
- Includes PCI, MMC host/timing, delay, polling, and bitfield APIs plus `sdhci.h` and `sdhci-pci.h`.
- Depends on generic SDHCI PCI DMA and resume helpers.
- Uses PCI config-space helpers extensively and SDHCI MMIO helpers for vendor register windows.

## Integration Points
- `sdhci_o2` is declared in `sdhci-pci.h` and used by the shared SDHCI PCI device table.
- The file overrides `mmc_host_ops.execute_tuning`, `mmc_host_ops.get_cd`, and for GG8 devices `mmc_host_ops.init_sd_express`.
- The resume hook reruns PCI setup before calling `sdhci_pci_resume_host()`.
- Capability flags steer the MMC core away from unsupported SDIO or into SD Express and hardware reset support for specific devices.

## Risks
- Vendor write-protect unlock/lock sequences surround many config writes; early returns can leave hardware partially configured.
- DLL lock detection intentionally polls a rapidly toggling bit, so timing changes can produce false recovery or missed recovery.
- Tuning mutates bus width temporarily, which is sensitive to error paths and host state restoration.
- SD Express entry depends on CLKREQ polling and vendor mode switches; fallback changes `ios.timing` to legacy.

## Test/Build Signals
- Build coverage requires O2 device IDs and `sdhci_o2` to resolve through the PCI SDHCI core.
- Runtime signals include stable card-detect logs, no PLL/DLL lock timeout messages, successful HS200/SDR104 tuning, correct MSI vector assignment, and SD Express fallback or mode-switch logs on GG8 hardware.
- Resume testing should verify that vendor register programming is restored and cards remain usable after system sleep.
