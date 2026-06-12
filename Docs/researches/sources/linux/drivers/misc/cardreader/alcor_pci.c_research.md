# Research: sources/linux/drivers/misc/cardreader/alcor_pci.c

## Purpose
Implements the PCI parent driver for Alcor Micro AU6601/AU6621/AU6625 card reader controllers and exposes SD/MMC and Memory Stick child devices through MFD.

## Important APIs/Data Structures
Defines `alcor_pci_cells` for SDMMC and MS child devices, per-device `struct alcor_dev_cfg` values, and the PCI ID table. Exports register helpers `alcor_write8`, `alcor_write16`, `alcor_write32`, `alcor_write32be`, `alcor_read8`, `alcor_read32`, and `alcor_read32be`. Driver callbacks are `alcor_pci_probe`, `alcor_pci_remove`, suspend, and resume.

## Control Flow
Probe enables the PCI device with managed helpers, allocates private state and an IDA id, requests regions, validates BAR0 as memory, maps it, disables interrupts, sets a coherent DMA mask, enables bus mastering, stores driver data, attaches private state as platform data to both MFD cells, adds child devices, and disables PCIe L0s/L1 link states. Remove tears down MFD children, frees the ID, clears bus mastering, and clears driver data. Resume disables L0s/L1 again.

## Dependencies
Depends on PCI APIs, managed MMIO mapping, DMA mask setup, MFD core, IDA allocation, and `<linux/alcor_pci.h>` for register constants, IDs, child names, and private structures.

## Integration Points
Child card-function drivers consume the exported register helpers and platform data from MFD cells. PCI device matching binds supported Alcor IDs to this parent.

## Risks
The static `alcor_pci_cells` array is mutated with per-device platform data during probe, which is acceptable for typical probe serialization but is shared global state. Link state disabling is repeated on resume to maintain controller reliability. Error unwinding must free the IDA id on all failures after allocation.

## Test/Build Signals
Build is controlled by `CONFIG_MISC_ALCOR_PCI`. Runtime signals include PCI ID match, successful BAR mapping and DMA mask setup, MFD child creation, interrupts disabled before child init, and clean child removal.
