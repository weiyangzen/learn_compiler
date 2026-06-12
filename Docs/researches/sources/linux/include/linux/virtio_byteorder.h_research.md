# Research: sources/linux/include/linux/virtio_byteorder.h

## Purpose
Provides endian conversion helpers for virtio-specific integer wrapper types. It abstracts legacy native-endian versus modern little-endian virtio behavior.

## Important APIs/Data Structures
Exports `virtio_legacy_is_little_endian` and conversion helpers for 16-, 32-, and 64-bit values: `__virtio*_to_cpu` and `__cpu_to_virtio*`.

## Control Flow
Callers determine whether the device should be treated as little-endian, then convert `__virtio16`, `__virtio32`, or `__virtio64` fields to CPU values and back. Modern devices are little-endian; legacy behavior can vary by architecture configuration.

## Dependencies
Includes `linux/types.h` and `uapi/linux/virtio_types.h`. It depends on kernel endian conversion primitives selected by architecture.

## Integration Points
Used by `virtio_config.h`, virtio drivers, and transports when reading or writing config space, vring fields, and protocol headers.

## Risks
Using raw loads instead of these helpers can break on big-endian or legacy virtio configurations. The `little_endian` argument must reflect negotiated device mode. Wrapper types help sparse catch misuse but only if preserved.

## Test/Build Signals
Build signals include little-endian and big-endian architecture builds. Runtime or unit validation should compare config and header parsing for modern and legacy devices across endian variants.
