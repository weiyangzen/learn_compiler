# Research: sources/linux/tools/testing/selftests/drivers/net/virtio_net/virtio_net_common.sh

## Purpose
Common virtio-net helper definitions for tests that need known virtio devices and debugfs feature filtering.

## Important APIs/Data Structures
`virtio_device_get`, `virtio_device_rebind`, `virtio_debugfs_get`, `check_virtio_debugfs`, `virtio_feature_present`, `virtio_filter_features_clear`, and `virtio_filter_feature_add`.

## Control Flow
The file declares net test environment variables for two pre-existing virtio-net devices and fixed test IPs. Helpers map a netdev to its virtio device through `/sys/class/net/<dev>/device`, unbind and bind it via `/sys/bus/virtio/drivers/virtio_net`, locate `/sys/kernel/debug/virtio/<device>`, validate required filter files, read `device_features`, and write feature filter controls.

## Dependencies
Requires sysfs, debugfs mounted with virtio debug files, virtio-net driver, and net kselftest discovery variables such as `NETIF_FIND_DRIVER=virtio_net`.

## Integration Points
Sourced by virtio-net shell tests to keep device rebinding and feature-filter details centralized.

## Risks
Unbind/rebind can rename, reset, or temporarily remove devices. Debugfs file names are a kernel-internal testing interface. Backtick command substitution and unquoted sysfs paths assume simple netdev/device names.

## Test/Build Signals
No standalone signal; `check_virtio_debugfs` exits with kselftest skip when the required debugfs interface is absent.
