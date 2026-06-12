# Research: sources/linux/tools/testing/selftests/drivers/net/virtio_net/basic_features.sh

## Purpose
Basic virtio-net feature test that verifies connectivity and behavior when the virtio MAC feature is filtered through debugfs.

## Important APIs/Data Structures
`virtio_device_rebind`, `virtio_feature_present`, `virtio_filter_feature_add`, `virtio_filter_features_clear`, `simple_if_init/fini`, `vrf_prepare/cleanup`, `ping_test`, and kselftest `check_driver`/`tests_run`.

## Control Flow
The test discovers two virtio-net interfaces from the net library's `NETIFS`, verifies their driver and debugfs feature-filter files, and prepares IPv4/IPv6 addressing. `initial_ping_test` checks simple connectivity. `f_mac_test` confirms `VIRTIO_NET_F_MAC` exists, verifies permanent address assignment before filtering, clears setup, filters feature 5 on both devices, rebinds devices, expects permanent assignment type to disappear, and confirms ping still works.

## Dependencies
Requires two back-to-back virtio-net interfaces, writable virtio debugfs filter files, `iproute2`, VRF helper support, and net forwarding kselftest libraries.

## Integration Points
Uses `virtio_net_common.sh` to bind debugfs operations to netdev names and participates in the kselftest net topology discovery model.

## Risks
Device rebind disrupts interfaces and depends on debugfs paths that may be unavailable in production kernels. The second feature-presence check appears intended for `h2` but queries `h1`, so it may not detect asymmetry.

## Test/Build Signals
Pass/fail is reported through forwarding-library `log_test`; missing debugfs exits with kselftest skip.
