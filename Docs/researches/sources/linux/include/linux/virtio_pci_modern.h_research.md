# Research: sources/linux/include/linux/virtio_pci_modern.h

## Purpose
Defines the modern virtio PCI device wrapper, I/O helpers, and accessors for capability-based virtio PCI devices. It abstracts common/config/notify/ISR/device/admin queue regions and queue management registers.

## Important APIs/Data Structures
Key type is `virtio_pci_modern_device`, holding PCI device, common config, notify base, ISR, device config, notify offsets, modern BAR info, and admin queue metadata. APIs read/write I/O values, read/write 64-bit queue addresses in two parts, get generation/status/features/queue counts, set status/features/queue parameters, probe/remove, and manage queue reset/admin queue indexes.

## Control Flow
The transport probes PCI capabilities into the modern device structure, negotiates features through common config, configures queue size and addresses, writes notification data, reads ISR/status, and tears down mappings on remove.

## Dependencies
Includes PCI, virtio config, and virtio PCI headers. It depends on MMIO accessors, PCI capability discovery, and virtio modern configuration layout.

## Integration Points
Used by the virtio PCI transport for modern and transitional devices, including admin queue support and per-queue reset capability.

## Risks
Capability offsets and BAR mappings must be validated before MMIO access. 64-bit queue address writes are split and require correct ordering. Queue reset and admin queue fields are optional and must be capability-gated.

## Test/Build Signals
Build signals are modern virtio PCI transport builds. Runtime validation includes modern device probe, feature negotiation, queue setup, notification offsets, config generation reads, queue reset, admin queue discovery, and remove cleanup.
