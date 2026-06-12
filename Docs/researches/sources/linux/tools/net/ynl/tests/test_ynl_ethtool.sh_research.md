# Research: sources/linux/tools/net/ynl/tests/test_ynl_ethtool.sh

## Purpose

`test_ynl_ethtool.sh` is a KTAP shell suite for the Python `ethtool.py` utility built on YNL.

## Important APIs and Data Structures

Key variables are `ynl_ethtool`, `NSIM_ID`, `NSIM_DEV_NAME`, `VETH_A`, `VETH_B`, `testns`, and `TESTS_NO`. Test functions cover default device info, statistics, ring parameters, coalesce, pause, features, channels, and timestamping.

## Control Flow

The script checks the tool path, traps cleanup, creates a namespace, provisions a netdevsim device, renames it, creates a veth pair, sets the KTAP plan, and runs each ethtool scenario. Some tests only show data; others also perform a set operation with specific attributes.

## Dependencies

It depends on Bash, KTAP helpers, `ip`, `modprobe`, netdevsim sysfs, veth support, and the Python `ethtool.py` script.

## Integration Points

The tests Makefile lists this wrapper in `TEST_PROGS`. It uses the `ethtool.py` file in the same directory and validates Python YNL behavior against both netdevsim and veth devices.

## Risks

Output checks are broad greps, so formatting regressions outside checked terms may pass. Netdevsim capability differences can affect set operations. Cleanup relies on sysfs deletion and namespace removal.

## Test and Build Signals

Good signals are KTAP pass lines for all eight scenarios, successful show and set commands, and cleanup without leftover namespace/device state.
