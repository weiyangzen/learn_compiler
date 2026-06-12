# Research: sources/linux/drivers/mmc/host/sdhci-pci.h

## Purpose
Shared private header for the SDHCI PCI driver family. It centralizes PCI device IDs, PCI matching macros, slot/chip data structures, fixup callback contracts, helper prototypes, and external fixup declarations used by vendor-specific PCI SDHCI files.

## Important APIs/Data Structures
- `struct sdhci_pci_fixes` describes per-chip quirks, PM policy, probe/add/remove hooks, ops table, card-detect GPIO override, and private-data size.
- `struct sdhci_pci_slot` binds one `sdhci_host` to a parent chip, card-detect override metadata, optional hardware reset callback, and aligned private storage.
- `struct sdhci_pci_chip` tracks the `pci_dev`, merged quirks, PM state flags, selected fixups, slot count, and slot pointers.
- `sdhci_pci_priv()` returns the vendor-private region inside a slot.
- `SDHCI_PCI_DEVICE`, `SDHCI_PCI_SUBDEVICE`, and `SDHCI_PCI_DEVICE_CLASS` build PCI ID table entries carrying a `sdhci_pci_fixes` pointer in `driver_data`.

## Control Flow
This header has no runtime execution by itself. Its definitions shape the PCI driver's probe flow: PCI IDs map to a fixup object, the core allocates a chip and slots, applies chip/slot callbacks, installs an `sdhci_ops` table, and later calls PM/remove hooks through the function pointers defined here.

## Dependencies
- Requires PCI constants and SDHCI/MMC types supplied by including translation units.
- Forward declares `struct sdhci_pci_chip` and `struct sdhci_pci_slot` before defining the fixup callback signatures.
- Exposes helpers implemented in the PCI SDHCI core, including UHS-II add/remove, resume, and DMA enable functions.

## Integration Points
- Vendor files such as the Synopsys, O2Micro, and Genesys Logic fixups define the `extern const struct sdhci_pci_fixes` objects declared here.
- The central PCI SDHCI core includes this header to build its PCI ID table and invoke fixup callbacks.
- UHS-II and runtime PM behavior is coordinated through optional fields in `struct sdhci_pci_fixes`.

## Risks
- Callback signature changes affect every vendor fixup and the core PCI driver.
- `driver_data` macro construction assumes vendor fixup objects follow the `sdhci_<cfg>` naming convention.
- `MAX_SLOTS` and slot-private storage layout are core assumptions shared with all fixups.
- Conditional PM fields must stay aligned with `CONFIG_PM_SLEEP` and `CONFIG_PM` users.

## Test/Build Signals
- Validated primarily by compiling all SDHCI PCI variants and ensuring every `extern` fixup object is defined.
- PCI ID table build failures, missing symbols, or callback prototype mismatches are the main compile-time indicators.
- Runtime validation is indirect through successful probe/remove/PM of devices that use the structures and macros in this header.
