# Research: sources/linux/drivers/virtio/virtio.c

## Purpose

`virtio.c` implements the core virtio bus. It registers the bus, matches virtio devices to virtio drivers, negotiates feature bits, manages device status transitions, handles config-change delivery, exposes sysfs attributes, supports PM/reset flows, and provides registration APIs for transports and drivers.

## Important APIs/Data Structures

- `virtio_bus` is the `struct bus_type` with match, uevent, probe, remove, IRQ affinity, and shutdown hooks.
- Exported APIs include `__register_virtio_driver()`, `unregister_virtio_driver()`, `register_virtio_device()`, `unregister_virtio_device()`, `is_virtio_device()`, `virtio_add_status()`, `virtio_reset_device()`, config change enable/disable helpers, and PM/reset helpers.
- Sysfs attributes expose `device`, `vendor`, `status`, `modalias`, and negotiated `features`.
- `virtio_index_ida` assigns stable `virtio%u` names.
- Feature arrays use `VIRTIO_FEATURES_U64S` and helper operations from virtio headers.

## Control Flow

`virtio_init()` registers the bus at core init time and initializes debugfs support. Transports call `register_virtio_device()`, which initializes the device, assigns an index/name, optionally attaches a device-tree child node, resets and acknowledges the device, initializes debug state, and calls `device_add()`.

When a driver matches, `virtio_dev_probe()` sets the DRIVER status, reads device features, intersects them with driver-supported features, applies debug feature filtering, preserves transport features, finalizes features through the transport, calls driver validation, verifies `FEATURES_OK` for modern devices, invokes the driver probe, marks the device ready if needed, runs optional scan, and enables config-change callbacks.

Removal disables config callbacks, calls the driver remove hook, warns if the driver did not reset the device, acknowledges the device again, and releases OF state. Shutdown breaks queues, synchronizes callbacks, and resets the device unless the driver supplies its own shutdown.

## Dependencies

This file depends on the Linux driver core, sysfs, IDA allocation, OF helpers, module infrastructure, virtio configuration operations, virtqueue synchronization helpers, `virtio_anchor` memory access policy callback, and optional `CONFIG_VIRTIO_HARDEN_NOTIFICATION`.

## Integration Points

- All virtio transports register discovered devices through this core.
- All virtio device drivers register through `__register_virtio_driver()`.
- `virtio_debug.c` hooks into device init, feature filtering, and exit.
- `virtio_anchor.c` can require restricted memory access, forcing modern devices with `VIRTIO_F_ACCESS_PLATFORM`.
- Device-tree child nodes can be associated with virtio child devices by compatible string.

## Risks

- Feature negotiation ordering is ABI-sensitive: debug filtering and driver validation occur before final `FEATURES_OK`.
- Config-change callbacks are protected by `config_lock`; incorrect enable/disable sequencing can drop or replay events unexpectedly.
- Removal relies on drivers resetting devices before returning from remove; the core only warns afterward.
- Shutdown must prevent further kicks/callbacks before reset to avoid wedged devices.
- Error paths set FAILED status, which can affect later restore/debug behavior.

## Test/Build Signals

Build signals include successful core build with `CONFIG_VIRTIO` and exported symbol resolution for virtio drivers/transports. Runtime signals include `/sys/bus/virtio` registration, modalias uevents, successful driver binding, correct feature negotiation, config-change callback delivery, PM freeze/restore and reset-prepare/reset-done flows, and clean unregister with IDA index release.
