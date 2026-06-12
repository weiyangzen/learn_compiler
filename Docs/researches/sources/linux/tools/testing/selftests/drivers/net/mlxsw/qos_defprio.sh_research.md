# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_defprio.sh

## Purpose
Tests port default priority classification for non-IP ingress traffic on mlxsw.

## Important APIs and Data Structures
Creates H1 and switch port `swp1`; `__test_defprio` programs `dcb app default-prio`, sends ARP replies with mausezahn, and watches `rx_frames_prio_N` ethtool counters. `test_defprio` covers all priorities and lower-priority behavior with an installed default of 3.

## Control Flow
Setup initializes H1, addresses `swp1`, and prepares VRF. Tests ping for baseline, then add/delete default-prio entries and use `busywait until_counter_is` to confirm packets land in the expected priority counter.

## Dependencies
Sources `lib.sh`; uses `dcb app`, `ethtool_stats_get`, mausezahn, `busywait`, and ping helpers.

## Integration Points
Connects DCB APP default-priority configuration to mlxsw ingress priority accounting for untagged/non-IP traffic.

## Risks
Counter names must exist on the port. Background traffic can perturb per-priority counters. The interaction of default priority 3 with explicit installs is hardware-policy-specific.

## Test/Build Signals
Signals are ten ARP frames counted on the expected priority and passing baseline ping. Requires two interfaces.
