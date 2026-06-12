# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/ethtool-common.sh

## Purpose
This support file centralizes netdevsim setup, teardown, and result accounting for ethtool-focused netdevsim shell tests.

## Important APIs/data structures
It defines `NSIM_ID`, `NSIM_DEV_SYS`, `NSIM_DEV_DFS`, `NSIM_NETDEV`, `num_passes`, and `num_errors`. Exported helper functions are `cleanup_nsim`, `cleanup`, `check`, and `make_netdev`.

## Control flow
On sourcing, it installs a `trap cleanup EXIT`. `make_netdev` records existing netdev names, loads `netdevsim` if needed, writes a new device request to `/sys/bus/netdevsim/new_device`, waits for udev, and returns the netdev name under the simulated device. `check` compares exit status and optional string output against expectations.

## Dependencies
It depends on bash, `lsmod`, `modprobe`, `udevadm`, `/sys/bus/netdevsim`, and `sysfs`/debugfs paths for netdevsim. Callers are expected to run as root.

## Integration points
This file is listed in the netdevsim Makefile as `TEST_FILES` and is sourced by ethtool coalesce, features, FEC, pause, and TC MQ visibility tests.

## Risks
`check` treats a non-empty fourth argument as expected failure, so callers must pass arguments carefully. `make_netdev` assumes the newly created simulated device has exactly one useful netdev path to echo.

## Test/build signals
It does not produce standalone pass/fail output. Its counters and cleanup are consumed by the tests that source it.
