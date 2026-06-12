# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/ethtool_lanes.sh

## Purpose
Tests ethtool lane selection on mlxsw ports in autonegotiated and forced modes.

## Important APIs and Data Structures
Defines `autoneg`, `autoneg_force_mode`, `check_lanes`, `check_unsupported_lanes`, `max_speed_and_lanes_get`, and `search_linkmode`. It queries link modes through `dev_linkmodes_params_get` and applies settings with `ethtool_set`.

## Control Flow
Setup brings two ports up, waits for link, skips if `ethtool` lacks a `Lanes:` field, then shuts ports down. Each test finds the maximum speed and lane count, iterates lane counts by halving, applies supported combinations, brings links up, checks negotiated lanes, and verifies an unsupported lane count fails.

## Dependencies
Uses forwarding `lib.sh` plus `../hw/ethtool_lib.sh`, `check_ethtool_lanes_support`, `busywait`, `wait_for_port_up`, and `ethtool`.

## Integration Points
Integrates mlxsw port link-mode advertisement with the generic ethtool selftest helpers and the kernel ethtool lanes API.

## Risks
Availability depends on hardware, cable, and driver exposing lanes. Link training can exceed timeouts. The helper `search_linkmode` returns 1 for found, which is intentionally inverted from normal shell truth.

## Test/Build Signals
Signals are lane count matches in `ethtool $dev`, failure of oversized lane requests, and final `$EXIT_STATUS`. Requires two cabled ports.
