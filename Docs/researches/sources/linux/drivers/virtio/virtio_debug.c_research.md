# Research: sources/linux/drivers/virtio/virtio_debug.c

## Purpose

`virtio_debug.c` provides debugfs facilities for virtio devices. It exposes advertised device feature bits and lets a developer filter negotiated driver feature bits before the virtio core finalizes features.

## Important APIs/Data Structures

- `virtio_debugfs_dir` is the root debugfs directory for virtio.
- Per-device files are `device_features`, `filter_features`, `filter_features_clear`, `filter_feature_add`, and `filter_feature_del`.
- Exported APIs are `virtio_debug_device_init()`, `virtio_debug_device_filter_features()`, `virtio_debug_device_exit()`, `virtio_debug_init()`, and `virtio_debug_exit()`.
- Feature filters use the device's `debugfs_filter_features` bit array.

## Control Flow

`virtio_debug_init()` creates the root `virtio` debugfs directory. `register_virtio_device()` calls `virtio_debug_device_init()` to create per-device entries. During probe, `virtio_debug_device_filter_features()` removes any filtered bits from `dev->features_array` before feature finalization. Device unregister removes the per-device tree, and virtio core exit removes the root.

## Dependencies

This file depends on debugfs, seq_file show helpers, virtio feature helpers, and virtio config access for reading device-advertised features.

## Integration Points

- Called directly from `virtio.c` during core init/exit, device register/unregister, and feature negotiation.
- Provides a manual testing hook for driver/device feature combinations.
- Uses standard debugfs permissions: advertised/filter feature lists are read-only, mutation endpoints are write-only.

## Risks

- Debugfs filtering can force unusual feature combinations and expose driver or device assumptions; it is intentionally a debug facility.
- There is no explicit serialization around filter bit writes versus probing in this file, so intended use is before or during controlled debug scenarios.
- If debugfs is unavailable, callers must tolerate no-op-like debugfs creation semantics.

## Test/Build Signals

Build signals require `CONFIG_VIRTIO_DEBUG` with virtio core symbols. Runtime signals include `/sys/kernel/debug/virtio/<device>/` entries, readable feature bit lists, successful add/delete/clear writes for valid bit numbers, `-EINVAL` for out-of-range bits, and observed feature removal during device probe.
