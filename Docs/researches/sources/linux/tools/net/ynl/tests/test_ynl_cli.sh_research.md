# Research: sources/linux/tools/net/ynl/tests/test_ynl_cli.sh

## Purpose

`test_ynl_cli.sh` is a KTAP shell test suite for the Python YNL CLI across multiple netlink families.

## Important APIs and Data Structures

Key variables are `ynl`, `NSIM_ID`, `NSIM_DEV_NAME`, `VETH_A`, `VETH_B`, `testns`, and `TESTS_NO`. Test functions cover family listing, netdev, ethtool, rt-route, rt-addr, rt-link, rt-neigh, rt-rule, and nlctrl operations.

## Control Flow

The script verifies the CLI path, registers cleanup, prints KTAP headers, creates a network namespace, adds netdevsim, renames it, creates veth peers, sets the plan, and runs each test function. Each function invokes `pyynl/cli.py` with `--family`, `--do` or `--dump`, and JSON request bodies, then checks output using simple greps.

## Dependencies

It depends on Bash, KTAP helpers, `ip`, `modprobe`, netdevsim sysfs, the Python YNL CLI, and netlink family availability.

## Integration Points

The tests Makefile lists it in `TEST_PROGS` and rewrites the `ynl` path on install. It broadens coverage beyond compiled C tests by exercising JSON CLI request parsing.

## Risks

The fixed namespace/device IDs can collide if cleanup fails. Output validation is mostly string-based. Several family tests skip only if the family is absent; operation failures are reported as KTAP failures.

## Test and Build Signals

Good signals are a KTAP plan of all registered tests, successful namespace/netdevsim setup, pass lines for each CLI family operation, and cleanup of the namespace and simulated device.
