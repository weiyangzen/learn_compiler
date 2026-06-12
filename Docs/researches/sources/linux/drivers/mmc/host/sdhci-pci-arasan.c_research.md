# Research: sources/linux/drivers/mmc/host/sdhci-pci-arasan.c

## Purpose

This file provides the PCI fixup block for Arasan SDHCI controllers with an integrated PHY. It is not a standalone PCI driver; instead it exports `sdhci_arasan` for the shared SDHCI PCI core to select through its PCI ID table. The file initializes and reprograms the PHY for legacy, high-speed, HS200, DDR50, HS400, and enhanced-strobe modes.

## Important APIs/Data Structures

- `struct arasan_host` stores `chg_clk`, the last programmed MMC clock, to avoid redundant PHY reconfiguration.
- `arasan_phy_read()` and `arasan_phy_write()` access PHY registers indirectly through `PHY_ADDR_REG` and `PHY_DAT_REG`.
- `arasan_phy_addr_poll()` and `arasan_phy_sts_poll()` wait for indirect-access completion and PHY status bits.
- `arasan_phy_init()` powers/calibrates IO pads and enables command, data, strobe, and clock pads.
- `arasan_phy_set()` applies mode, output/input tap delays, drive type, DLL trim, and frequency selection.
- `arasan_sdhci_pci_ops` overrides SDHCI `set_clock` so PHY settings follow clock/timing changes.

## Control Flow

When the PCI core probes an Arasan device, `arasan_pci_probe_slot()` marks the card non-removable and 8-bit capable, then initializes the PHY. Host registration continues through the generic SDHCI PCI core.

During runtime clock changes, `arasan_sdhci_set_clock()` calls generic `sdhci_set_clock()` and then `arasan_select_phy_clock()`. The selector skips programming if the MMC clock is unchanged, maps the clock to a PHY frequency code, and chooses PHY mode/tap settings based on `mmc->ios.timing` or whether enhanced strobe is active. Non-legacy modes program DLL trim/frequency and wait for DLL ready.

## Dependencies

The file depends on the shared SDHCI PCI infrastructure (`sdhci-pci.h`), SDHCI core helpers, Linux PCI definitions, and delay/ktime helpers. It assumes the parent PCI core provides `sdhci_pci_enable_dma()` and consumes `const struct sdhci_pci_fixes sdhci_arasan`.

## Integration Points

The integration point is the PCI core's `pci_ids[]` entry for Arasan PHY eMMC, which references this exported fixup. The fixup contributes custom `sdhci_ops`, private data size, and slot-probe behavior. It configures the MMC host as non-removable and 8-bit, matching eMMC-oriented hardware.

## Risks

The indirect PHY access loops use short 100 microsecond timeouts and busy-wait style polling; slow or wedged hardware returns `-EBUSY` and can fail probe or mode switching. `arasan_select_phy_clock()` ignores return values from `arasan_phy_set()`, so runtime PHY reprogramming failures may be silent. Enhanced strobe is detected by presence of the host op rather than the current `ios->enhanced_strobe` value. Tap constants are hard-coded and mode-specific, so new PHY revisions may need separate fixups.

## Test/Build Signals

Build coverage requires SDHCI PCI and the Arasan PCI ID path. Runtime validation should include probe-time PHY calibration, non-removable 8-bit eMMC enumeration, mode transitions through legacy, HS, HS200, DDR52/DDR50, HS400, and enhanced strobe, repeated clock changes that should skip redundant PHY writes, and failure injection or logging around PHY busy/DLL-ready timeouts.
