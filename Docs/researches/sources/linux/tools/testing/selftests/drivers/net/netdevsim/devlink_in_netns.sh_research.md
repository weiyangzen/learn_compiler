# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/devlink_in_netns.sh

## Purpose
This script verifies that a `netdevsim` device created inside a network namespace exposes its devlink instance and devlink ports correctly from that namespace.

## Important APIs/data structures
Constants are `BUS_ADDR=10`, `PORT_COUNT=4`, `DEV_NAME`, `SYSFS_NET_DIR`, `DL_HANDLE`, and `NETNS_NAME=testns1`. `port_netdev_get` queries `devlink -N ... port show -j` with `cmd_jq`.

## Control flow
`setup_prepare` loads `netdevsim`, creates `testns1`, then writes `"BUS_ADDR PORT_COUNT"` to `/sys/bus/netdevsim/new_device` from inside the namespace. `check_devlink_test` confirms the devlink handle is visible. `check_ports_test` iterates all ports, resolves each netdev name from devlink JSON, and confirms `ip -n` can see it.

## Dependencies
The script sources forwarding `lib.sh` and uses `devlink`, `ip netns`, `jq`, and netdevsim sysfs. It requires permissions for module loading and namespace creation.

## Integration points
The primary integration point is the `devlink -N <netns>` userspace ABI. The test also ties devlink port objects to netdevs under `/sys/bus/netdevsim/devices/.../net`.

## Risks
It busy-waits for sysfs network directory creation and assumes netdevsim device creation from inside the namespace succeeds synchronously enough. Cleanup assumes the namespace and device exist.

## Test/build signals
`tests_run` reports two kselftest cases: devlink handle visibility and port/netdev visibility. The script exits with `EXIT_STATUS`.
