# Research: sources/linux/include/linux/virtio_pci_legacy.h

## Purpose
Defines the legacy virtio PCI device wrapper and accessors for pre-modern virtio PCI devices. It isolates legacy BAR and I/O-port handling behind a small API.

## Important APIs/Data Structures
Important type is `virtio_pci_legacy_device`, containing a PCI device pointer, I/O address, and device ID. APIs read device and driver features, get/set queue addresses, set queue vectors, get/set status, get ISR, probe, and remove legacy device state.

## Control Flow
Virtio PCI transport probes a legacy PCI function, initializes `virtio_pci_legacy_device`, reads features, configures queues via legacy registers, handles status and interrupts, and removes mappings during teardown.

## Dependencies
Includes module device table, PCI, and virtio PCI headers. It depends on PCI I/O accessors and legacy virtio register layout definitions.

## Integration Points
Used by the virtio PCI transport when supporting legacy devices alongside modern capability-based devices.

## Risks
Legacy register access has different endian and ordering rules than modern virtio. Queue address width and I/O port lifetime must be handled carefully. Feature negotiation must account for legacy feature limitations.

## Test/Build Signals
Build signals include virtio PCI legacy support. Runtime tests should cover legacy device probe, feature negotiation, queue setup, ISR/status handling, interrupt vectors, and remove cleanup.
