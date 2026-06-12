# Research: sources/linux/include/uapi/linux/virtio_mmio.h

## Purpose
Defines the register layout for the virtio MMIO transport. It provides stable offsets for device identification, feature negotiation, queue setup, interrupts, status, shared memory, and device-specific configuration space.

## Important APIs/data structures
The file exports `VIRTIO_MMIO_*` register offsets, interrupt bits `VIRTIO_MMIO_INT_VRING` and `VIRTIO_MMIO_INT_CONFIG`, magic/version/device/vendor registers, queue address registers, and config-space base offset `VIRTIO_MMIO_CONFIG`.

## Control flow
A guest driver reads magic/version/device/vendor, negotiates device and driver feature pages, configures queue selection and queue memory addresses, marks queues ready, handles interrupts, acknowledges status bits, and accesses device-specific config after the transport header.

## Dependencies
This header is pure constants and has no includes in the visible ABI portion.

## Integration points
Used by virtio MMIO platform drivers, device-tree or ACPI-described virtio devices, and emulators exposing memory-mapped virtio transports.

## Risks
Register offsets are ABI contracts; shifting values breaks all MMIO devices. Legacy registers such as guest page size and PFN coexist with modern queue address registers, so version-specific handling matters.

## Test/build signals
Build signal is successful inclusion by transport code. Runtime signals include MMIO device discovery, feature negotiation, queue setup, interrupt ack behavior, config generation reads, and shared-memory region discovery.
