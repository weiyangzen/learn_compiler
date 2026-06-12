# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_activity_notify.sh

## Purpose

`bridge_activity_notify.sh` tests bridge FDB activity notification behavior. It verifies that static FDB entries with `activity_notify` can transition from inactive to active when traffic arrives, active to inactive after ageing, and that the `norefresh` flag preserves the `updated` timer.

## Important APIs and Data Structures

- `ALL_TESTS` contains `new_inactive_test`, `existing_active_test`, and `norefresh_test`.
- Topology setup uses `h1_create()`, `h2_create()`, `switch_create()`, and `setup_prepare()`.
- `fdb_active_wait()` and `fdb_inactive_wait()` poll `bridge -d fdb get` output for the `inactive` flag.
- Tests use bridge FDB modifiers `static`, `activity_notify`, `inactive`, and `norefresh`.
- `LOW_AGEING_TIME`, `busywait`, `slowwait`, `bridge_ageing_time_get`, `check_err`, and `log_test` come from the sourced forwarding `lib.sh`.

## Control Flow

The script first checks that `bridge fdb help` supports `activity_notify`; otherwise it exits with kselftest skip. Setup assigns four netdevs to two hosts and two switch ports, prepares VRFs, initializes host addresses, creates bridge `br1` with multicast snooping disabled and low ageing time, enslaves the switch ports, and runs the selected tests. Each test resets `RET`, programs an FDB entry, performs traffic or waits for ageing, checks bridge FDB state, logs the result, and deletes the test FDB entry.

## Dependencies

It depends on root-capable forwarding selftest infrastructure, `lib.sh`, `ip`, `bridge`, `jq` for JSON FDB parsing in `norefresh_test`, mausezahn via `$MZ`, VRF helpers, and bridge support for FDB activity notification controls.

## Integration Points

The script integrates with the forwarding kselftest harness through `NUM_NETIFS`, `ALL_TESTS`, `setup_prepare`, `setup_wait`, `tests_run`, and `EXIT_STATUS`. It directly targets Linux bridge FDB state and bridge ageing behavior, using generated traffic from the host-side interfaces to trigger data-plane learning/activity updates.

## Risks

FDB ageing and activity transitions are timing-sensitive. `existing_active_test` waits for twice the bridge ageing time, so the test can be slow or flaky on overloaded systems. Output parsing depends on `bridge -d` and JSON fields such as `updated`. The test assumes the chosen MAC is not otherwise present in the bridge FDB.

## Test and Build Signals

An early skip is expected when `iproute2` lacks `activity_notify`. Passing signals are an inactive static entry becoming active after mausezahn traffic, an existing active entry becoming inactive after ageing, and JSON `updated` time resetting or not resetting according to `norefresh`. Overall status is reported through `EXIT_STATUS`.
