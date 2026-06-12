# Research: sources/linux/tools/net/ynl/tests/ynl_nsim_lib.sh

## Purpose

`ynl_nsim_lib.sh` provides shared netdevsim setup and cleanup for small YNL shell wrappers.

## Important APIs and Data Structures

It defines `NSIM_ID`, `NSIM_DEV`, `KSFT_SKIP`, `nsim_cleanup()`, and `nsim_setup()`. The setup configures a simulated network device named `nsim0` with IPv4 and IPv6 addresses.

## Control Flow

`nsim_setup()` loads `netdevsim`, checks the sysfs creation interface, installs an EXIT trap, creates one simulated device, waits for udev, discovers the netdev name, renames it to `nsim0`, brings it up, and assigns `192.168.1.1/24` plus `2001:db8::1/64`. `nsim_cleanup()` deletes the device through sysfs.

## Dependencies

It depends on Bash, `modprobe`, netdevsim sysfs files, `udevadm`, `ls`, `head`, and `ip`.

## Integration Points

`devlink.sh`, `ethtool.sh`, `rt-addr.sh`, and `rt-route.sh` source this file before running their compiled tests. The address and device names are hard-coded expectations in route/address tests.

## Risks

The fixed `NSIM_ID=1337` and device name `nsim0` can collide with existing state. Setup exits with skip only when netdevsim is unavailable; later command failures may be hard failures. Cleanup ignores deletion errors.

## Test and Build Signals

Good signals are presence of `/sys/bus/netdevsim/new_device`, successful device discovery, renamed/up `nsim0`, configured addresses, and cleanup removing the sysfs device.
