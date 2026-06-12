# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_counter_scale.sh

## Purpose
Helper library for scaling RIF L3 statistics counters across many VLAN RIFs.

## Important APIs and Data Structures
Exports `RIF_COUNTER_NUM_NETIFS=2`, address-format helpers, host setup/cleanup, `rif_counter_test`, and `rif_counter_traffic_test`. It creates VLANs on H2 and enables `l3_stats` in an `ip -b` batch.

## Control Flow
A harness calls setup, enables counters for `count` VLANs, then may send traffic to a decreasing subset of VLAN IDs. The traffic test injects one tagged UDP packet per selected VLAN and busy-waits until `hw_stats_get l3_stats` reports one received packet.

## Dependencies
Depends on generic forwarding helpers, `vlan_create/destroy`, `ip -b`, `$MZ`, `hw_stats_get`, `busywait`, and `TC_HIT_TIMEOUT` supplied by the parent environment.

## Integration Points
Provides reusable scale coverage for mlxsw per-RIF L3 statistics resource allocation and packet accounting.

## Risks
Large counts create many VLAN netdevices and batch commands. Cleanup destroys VLANs by count, so caller must pass the same count. Traffic checks depend on exact one-packet counters and no background traffic.

## Test/Build Signals
Signals are successful batch `l3_stats on` and observed one-packet hardware stat increments. Library file, not standalone.
