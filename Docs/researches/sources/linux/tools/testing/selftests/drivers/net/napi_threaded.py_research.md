# Research: sources/linux/tools/testing/selftests/drivers/net/napi_threaded.py

## Purpose
This Python kselftest verifies persistence and per-NAPI override behavior for threaded NAPI state across queue-count changes.

## Important APIs/Data Structures
It uses `NetDrvEnv` with `queue_count=2`, `NetdevFamily` netlink operations `napi_get` and `napi_set`, sysfs `/sys/class/net/<ifname>/threaded`, and ethtool channel commands.

## Control Flow
Helper assertions check threaded state and PID presence. `_setup_deferred_cleanup` records channel count and threaded state for deferred restoration. `napi_init` checks persistent configuration when NAPI IDs are deallocated and reallocated. `change_num_queues` verifies device-level threaded state persists across queue changes. `enable_dev_threaded_disable_napi_threaded` verifies a per-NAPI disabled override survives queue changes.

## Dependencies
It depends on the Python selftest library, netdev generic netlink NAPI support, ethtool channel control, sysfs threaded NAPI control, and a driver with at least two combined queues.

## Integration Points
The script integrates sysfs device-level threaded control with netdev-genl per-NAPI state and ethtool queue reconfiguration.

## Risks
Drivers that cannot change combined queue count or do not expose NAPI netlink data will fail or skip through assertions. Queue reconfiguration is disruptive, making deferred cleanup important.

## Test/Build Signals
Signals are kselftest equality checks on `threaded` values and PID presence after each state transition.
