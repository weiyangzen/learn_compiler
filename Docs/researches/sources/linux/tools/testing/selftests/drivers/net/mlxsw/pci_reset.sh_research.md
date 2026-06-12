# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/pci_reset.sh

## Purpose
Verifies that mlxsw PCI reset support exposes only the expected reset method and that a reset recreates netdevices.

## Important APIs and Data Structures
Single test `pci_reset_test` parses `$DEVLINK_DEV` into bus and BDF, reads `/sys/bus/pci/devices/$bdf/reset_method`, captures `ifindex` of `$swp1`, writes to the PCI `reset` file, waits for udev, and compares ifindex after reset.

## Control Flow
There is no setup beyond assigning `swp1`. The test fails if the devlink device is not PCI, lacks reset support, exposes a reset method other than `bus`, or retains the same ifindex after reset.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; depends on sysfs PCI reset files, `ip -j link`, `jq`, and `udevadm settle`.

## Integration Points
Connects devlink device naming to PCI reset plumbing and netdev lifecycle behavior for mlxsw.

## Risks
Writing sysfs reset is disruptive and can affect the whole device. If udev naming is slow or different, the post-reset `ip link show dev $swp1` lookup can fail. Non-PCI devlink devices are treated as test failures.

## Test/Build Signals
Pass is reset method `bus` and changed ifindex. Requires one interface and permission to reset PCI hardware.
