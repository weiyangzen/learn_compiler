# Research: sources/linux/include/linux/virtio_pci_admin.h

## Purpose
Declares helper APIs for virtio PCI administration commands. These helpers query and modify legacy I/O and device-partition capabilities through the PCI admin command interface.

## Important APIs/Data Structures
Exports `virtio_pci_admin_has_legacy_io`, `virtio_pci_admin_has_dev_parts`, `virtio_pci_admin_mode_set`, `virtio_pci_admin_obj_destroy`, and `virtio_pci_admin_dev_parts_set`.

## Control Flow
Virtio PCI code checks whether a device supports admin operations, sets admin mode, programs device partition data through a scatterlist, or destroys admin objects by type and ID.

## Dependencies
Includes types and PCI headers, and references scatterlists through function parameters. It depends on virtio PCI admin queue support and PCI device state.

## Integration Points
Used by virtio PCI transport code managing modern administrative features, legacy I/O exposure, and device partitioning.

## Risks
Admin commands affect device-wide configuration and must be serialized with probe/remove and feature negotiation. Scatterlist data must match device-expected layout. Capability checks should gate every command on unsupported hardware.

## Test/Build Signals
Build signals are virtio PCI admin-enabled builds. Runtime validation includes capability detection, mode changes, partition programming, object destruction, error returns from unsupported devices, and reset interactions.
