# Research: sources/linux/include/uapi/linux/virtio_pcidev.h

## Purpose
Defines a virtio PCI device management message ABI for operations that manipulate PCI devices through a virtio-style protocol.

## Important APIs/data structures
`enum virtio_pcidev_ops` names operations such as read, write, config access, region mapping, IRQ masking/unmasking, and device reset. `struct virtio_pcidev_msg` carries operation, flags, BAR, offset, size, address, and value fields.

## Control flow
A requester fills a `virtio_pcidev_msg` with the desired operation and addressing metadata, sends it to the provider, and interprets the completed message or side effects according to the operation code.

## Dependencies
It includes `linux/types.h` for fixed-width ABI fields.

## Integration points
The header is relevant to virtualized PCI device access layers and user-space or kernel components that broker PCI configuration and BAR operations through virtio.

## Risks
Incorrect field interpretation can target the wrong BAR, offset, or size. Because messages describe low-level PCI operations, validation failures can lead to device misconfiguration or guest/host isolation issues.

## Test/build signals
Build checks ensure the header remains consumable. Runtime tests should cover config reads/writes, MMIO/PIO region accesses, IRQ state changes, reset behavior, and invalid operation rejection.
