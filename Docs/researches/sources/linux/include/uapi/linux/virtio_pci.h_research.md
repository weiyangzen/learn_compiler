# Research: sources/linux/include/uapi/linux/virtio_pci.h

## Purpose
Defines the virtio PCI transport ABI for both legacy and modern PCI devices, including register offsets, PCI capability layouts, common configuration structures, notification mapping, and administrative command formats.

## Important APIs/data structures
The header exports legacy IO BAR offsets, ISR and MSI constants, modern capability IDs, `struct virtio_pci_cap`, `virtio_pci_cap64`, `virtio_pci_notify_cap`, `virtio_pci_common_cfg`, `virtio_pci_modern_common_cfg`, `virtio_pci_cfg_cap`, and a large set of `virtio_admin_cmd_*` structures.

## Control flow
Drivers discover PCI capabilities, map common/notify/isr/device config regions, negotiate features, configure queues, and use admin queues for command list discovery, legacy access, notify info, capability exchange, resource objects, device parts, and mode changes.

## Dependencies
It includes `linux/types.h`, `linux/virtio_config.h`, and `linux/virtio_types.h`; some macros use kernel division helpers made visible for UAPI builds.

## Integration points
Used by virtio PCI drivers, SR-IOV and admin queue management, VMM PCI emulation, and tools that inspect PCI capability layouts.

## Risks
PCI capability offsets, packed layouts, and queue address fields are strict ABI. Admin command growth creates compatibility risk if status, group, or resource object fields are mis-sized or not feature-gated.

## Test/build signals
Signals include PCI probe, legacy and modern device bring-up, MSI-X vector programming, queue reset/admin queue tests, SR-IOV capability paths, and UAPI compile checks.
