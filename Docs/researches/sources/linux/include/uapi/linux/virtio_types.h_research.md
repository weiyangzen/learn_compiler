# Research: sources/linux/include/uapi/linux/virtio_types.h

## Purpose
Provides bitwise-marked virtio-endian integer typedefs used by virtio UAPI structures.

## Important APIs/data structures
Defines `__virtio16`, `__virtio32`, and `__virtio64` as bitwise aliases of `__u16`, `__u32`, and `__u64`.

## Control flow
There is no runtime flow. The compile-time flow is type annotation: structures in other virtio headers use these typedefs to mark fields whose endian interpretation follows virtio rules.

## Dependencies
It includes `linux/types.h` for base integer types and bitwise annotations.

## Integration points
Included by most virtio device and ring headers, including network, PCI, ring, SCSI, sound, SPI, and memory headers.

## Risks
Treating these fields as native-endian integers without conversion can break cross-endian guests or devices. Removing bitwise annotations would weaken sparse/static checking.

## Test/build signals
Build signals include sparse or compiler checks against consumers. Runtime endian tests on non-little-endian configurations are the strongest validation.
