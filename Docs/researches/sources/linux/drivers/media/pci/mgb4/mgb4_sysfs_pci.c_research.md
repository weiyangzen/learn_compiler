# Research: sources/linux/drivers/media/pci/mgb4/mgb4_sysfs_pci.c

## Purpose
`mgb4_sysfs_pci.c` implements PCI-device-level sysfs attributes for MGB4 cards.

## Important APIs/Data Structures
It defines show handlers for card/module metadata such as module type/version and serial number, then exposes them through `mgb4_pci_attrs` and `ATTRIBUTE_GROUPS(mgb4_pci)` usage in core.

## Control Flow
After core probe initializes device state and adds PCI groups, userspace reads attributes from the PCI device. Values are formatted from `struct mgb4_dev` fields populated during SPI flash serial read and I2C module-version detection.

## Dependencies
It depends on Linux sysfs/device attribute APIs and `struct mgb4_dev` from core.

## Integration Points
`mgb4_core.c` calls `device_add_groups` and `device_remove_groups` with the PCI attribute group.

## Risks
If module detection failed but probe continued for flashing, metadata may show unknown/default values; user-space tooling must handle that state.

## Test/Build Signals
Runtime signals are readable PCI sysfs files after probe, correct serial/module values when hardware is present, and group removal on driver detach.
