# Research: sources/linux/include/linux/bcma/bcma_driver_pci.h

## Purpose
This header defines the BCMA PCI/PCIe core register map, translation windows, MDIO/SERDES access constants, host-mode state, and PCI driver helpers.

## Important APIs/Data Structures
It provides `BCMA_CORE_PCI_*` offsets and masks for control, arbiter, interrupts, mailboxes, GPIO, SB-to-PCI translation, config access, MDIO, indirect PCIe registers, SPROM, protocol diagnostics, DLLP/PLP, and SERDES. Host-mode structures include PCI controller resources and config-space locking when enabled. `struct bcma_drv_pci` connects the BCMA PCI core with host/device mode state and helper APIs.

## Control Flow
PCI setup code configures translation windows, interrupt masks, config-space access, MDIO/SERDES parameters, and optionally host bridge resources. Device-mode drivers use the core through BCMA helpers; host-mode code exposes a PCI controller.

## Dependencies
It depends on Linux types, PCI types, resources, spinlocks, and `CONFIG_BCMA_DRIVER_PCI_HOSTMODE`.

## Integration Points
BCMA PCI host support, wireless PCIe devices, SPROM shadow reads, ASPM/SERDES workarounds, and interrupt routing use this header.

## Risks
Risks include register-revision mismatches, config-space locking errors, invalid translation masks, MDIO transaction timeouts, and host-mode code compiled without required platform resources.

## Test/Build Signals
Build both host-mode and non-host-mode configurations. Runtime signals include PCI enumeration, config reads/writes, IRQ delivery, link-up diagnostics, and correct SPROM access.
