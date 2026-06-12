# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00pci.h

## Purpose
`rt2x00pci.h` declares the small public PCI glue interface shared by rt2x00 PCI chip drivers. It exposes generic probe/remove helpers and power-management operations.

## Important APIs/Data Structures
- `rt2x00pci_probe(struct pci_dev *pci_dev, const struct rt2x00_ops *ops)` initializes a PCI rt2x00 device using chip-specific operations.
- `rt2x00pci_remove(struct pci_dev *pci_dev)` removes a device initialized by the generic probe helper.
- `extern const struct dev_pm_ops rt2x00pci_pm_ops` provides suspend/resume callbacks for chip-specific `struct pci_driver` instances.

## Control Flow
The header has no executable control flow. Chip modules include it, define a PCI id table and chip-specific `struct rt2x00_ops`, call `rt2x00pci_probe()` from their probe function, and use `rt2x00pci_remove` plus `rt2x00pci_pm_ops` in the PCI driver definition.

## Dependencies
It depends on `<linux/io.h>` and `<linux/pci.h>`, plus rt2x00 core type declarations available through the include stack. Its declarations are implemented by `rt2x00pci.c`.

## Integration Points
This file is the contract between chip modules such as RT61 PCI and the common bus layer. It hides BAR mapping, mac80211 allocation, PCI resource setup, and PM delegation behind a stable probe/remove API.

## Risks
The helper interface assumes the caller's `struct rt2x00_ops` is valid for the device and remains in static storage. A chip driver that bypasses these helpers must reproduce PCI setup, DMA mask, register allocation, and rt2x00lib probe ordering correctly.

## Test/Build Signals
Compilation of PCI chip drivers verifies the prototypes and PM symbol. Runtime signals are indirect: chip probe should enter the common PCI path, removal should release all resources, and PM callbacks should call rt2x00lib suspend/resume without chip-local boilerplate.
