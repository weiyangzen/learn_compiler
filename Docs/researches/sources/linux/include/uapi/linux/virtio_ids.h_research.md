# Research: sources/linux/include/uapi/linux/virtio_ids.h

## Purpose
Provides the canonical virtio device ID registry exposed to user space and transport headers. It maps device classes such as net, block, SCSI, input, vsock, IOMMU, mem, sound, PMEM, SCMI, I2C, watchdog, and SPI to stable numeric IDs.

## Important APIs/data structures
The file is entirely macro definitions. `VIRTIO_ID_*` values identify modern virtio device types. `VIRTIO_TRANS_ID_*` values identify transitional PCI device IDs for legacy-compatible devices.

## Control flow
There is no runtime control flow. The lookup flow is declarative: transports expose a numeric device ID, drivers compare it against these constants, and device-specific headers/probes bind on the matching value.

## Dependencies
The header has no type includes and is deliberately lightweight so it can be included by many virtio UAPI headers without creating dependency cycles.

## Integration points
It is included by virtio device protocol headers such as `virtio_net.h`, `virtio_rng.h`, `virtio_pmem.h`, `virtio_mem.h`, `virtio_vsock.h`, and transport code that advertises or matches devices.

## Risks
Reusing an ID or changing an existing value would break device discovery across guests, hypervisors, firmware, and user-space emulators. Transitional IDs must remain aligned with the legacy PCI transport expectations.

## Test/build signals
Build validation is mostly compile-time inclusion. Functional signals are driver probe tests or emulator compatibility tests showing that advertised IDs bind to the intended virtio drivers.
