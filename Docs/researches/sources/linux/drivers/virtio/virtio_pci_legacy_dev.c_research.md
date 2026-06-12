# Research: sources/linux/drivers/virtio/virtio_pci_legacy_dev.c

## Purpose
This file provides low-level exported helpers for probing and accessing legacy virtio PCI devices. It owns BAR0 region mapping and direct reads/writes of the legacy register layout, leaving virtqueue policy and generic virtio config ops to `virtio_pci_legacy.c`.

## Important APIs and Data Structures
The exported APIs include `vp_legacy_probe()`, `vp_legacy_remove()`, feature accessors, status accessors, queue/config MSI-X vector helpers, queue address programming, queue enable detection, and queue size reads. They operate on `struct virtio_pci_legacy_device`, which carries the PCI device, mapped IO base, ISR pointer, and virtio ID.

## Control Flow
Probe validates the legacy PCI device ID range `0x1000..0x103f` and ABI revision, sets DMA masks with a coherent-mask adjustment for the legacy queue PFN format, requests BAR0, maps it, initializes the ISR pointer, and derives the virtio ID from subsystem IDs. Removal unmaps BAR0 and releases the region. The remaining helpers perform direct register operations: feature and status reads/writes, queue selection before queue registers, queue/config vector assignment with readback flushes, and queue PFN programming.

## Dependencies
The file depends on PCI resource management, PCI iomap/iounmap, DMA mask APIs, legacy virtio PCI register definitions, module export infrastructure, and standard IO accessors.

## Integration Points
`virtio_pci_legacy.c` consumes these helpers to implement `virtio_config_ops` and queue setup. Other modules can also link against the exported symbols if they need raw legacy virtio PCI access. The common PCI driver indirectly relies on this file when legacy probing is enabled.

## Risks
The legacy ID and revision checks intentionally reject non-legacy or unsupported transitional devices. DMA setup warnings are nonfatal, so platforms with unsuitable DMA masks might continue but later fail queue operation. BAR0 must remain stable after mapping. Queue selection is implicit global device state, so callers must sequence queue register accesses carefully.

## Test and Build Signals
Build signals include exported symbol availability when the legacy device helper is compiled. Runtime signals include successful BAR0 reservation/mapping, correct subsystem-derived virtio IDs, readable feature/status registers, queue size reads returning nonzero for valid queues, vector readback not returning `VIRTIO_MSI_NO_VECTOR` on success, and clean unmap/release on removal.
