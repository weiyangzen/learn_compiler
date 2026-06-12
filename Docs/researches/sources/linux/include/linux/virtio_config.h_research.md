# Research: sources/linux/include/linux/virtio_config.h

## Purpose
Defines virtio transport configuration operations and high-level helpers for feature negotiation, virtqueue discovery, device readiness, shared memory regions, endian-aware config-space access, and optional queue reset support.

## Important APIs/Data Structures
Important structures are `virtio_shm_region`, `virtqueue_info`, `virtio_config_ops`, and `virtio_map_ops`. Helpers test/set/clear feature bits, obtain full feature arrays, check DMA quirks, find virtqueues, synchronize callbacks, mark devices ready, query bus names and shared memory, set affinity, convert endian values, and read/write config fields with typed macros and generation-stable multi-byte reads.

## Control Flow
A transport fills `virtio_config_ops`. A driver negotiates features, finds virtqueues, initializes device-specific state, calls `virtio_device_ready`, and uses `virtio_cread`/`virtio_cwrite` helpers for config space. Multi-field reads retry if the config generation changes during access.

## Dependencies
Includes err, bug, virtio core, virtio byteorder, compiler types, and virtio config uapi. It depends on transport implementations for the ops table, RCU for fallback callback synchronization, and feature helpers for bit storage.

## Integration Points
Used by every virtio driver and transport. It connects device-specific config structures from UAPI headers with transport-specific get/set callbacks and queue creation.

## Risks
Config ops are generally not atomic-context safe and helpers call `might_sleep`. Feature checks enforce that drivers advertised feature bits, so tables must be correct. `virtio_device_ready` ordering matters for notification hardening. Typed config macros rely on exact member types and offsets.

## Test/Build Signals
Build signals include virtio drivers across transports and feature configurations. Runtime tests should cover feature negotiation, typed config reads/writes, generation retry behavior, shared memory lookup, queue reset, callback synchronization, and notification delivery after DRIVER_OK.
