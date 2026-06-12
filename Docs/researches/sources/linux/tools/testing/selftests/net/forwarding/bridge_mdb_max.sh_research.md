# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_mdb_max.sh

## Purpose
This selftest validates bridge multicast group accounting and admission limits. It checks `mcast_n_groups` and `mcast_max_groups` for port and per-port-VLAN contexts across 802.1d, 802.1q, and per-VLAN multicast snooping modes.

## Important APIs and Data Structures
Top-level tests are `test_8021d`, `test_8021q`, `test_8021qvs`, and `test_mdb_count_warning`. Helpers generate IPv4/IPv6 groups with source lists, add/delete entries through `bridge mdb`, and inspect counters through JSON `bridge -j -d link show` and `bridge -j -d vlan show`. Context-specific helpers such as `bridge_port_ngroups_get`, `bridge_port_maxgroups_set`, and `bridge_port_vlan_maxgroups_set` abstract port versus VLAN accounting.

## Control Flow
`setup_prepare` creates hosts and VRF forwarding but each top-level test creates and destroys its bridge mode. Reporting tests add groups and confirm counts rise and fall. Cross-VLAN tests ensure VLAN-scoped accounting remains separate. Max-groups tests cover zero, too-low, and too-many-entry cases and validate rejection paths. VLAN attribute and snooping-toggle tests verify counter visibility and persistence. Warning tests inspect `dmesg` for `br_multicast_port_ngroups_dec` warnings after flush/state transitions.

## Dependencies
It sources `lib.sh` and `tc_common.sh`. It requires iproute2 support for `bridge link ... mcast_max_groups`, `bridge vlan global`, `jq`, `dmesg`, and multicast snooping features.

## Integration Points
The script directly exercises bridge multicast resource accounting used by MDB configuration and VLAN multicast snooping.

## Risks
Counter tests are vulnerable to stale bridge state, JSON schema drift, and pre-existing kernel warnings in `dmesg`. Error-message checks depend on iproute2/kernel wording for some configuration failures.

## Test/Build Signals
The script skips when iproute2 lacks `mcast_max_groups`. Passing indicates MDB counters, limits, per-VLAN accounting, and flush paths stay internally consistent.
