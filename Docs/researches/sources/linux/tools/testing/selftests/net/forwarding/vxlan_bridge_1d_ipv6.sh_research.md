# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_ipv6.sh

## Purpose
Tests an IPv6-underlay 802.1d VXLAN bridge while carrying both IPv4 and IPv6 inner traffic. It verifies local and remote pings, flooding, static unicast, TTL/TOS inheritance, ECN encapsulation/decapsulation, and reconfiguration behavior.

## Important APIs/data structures
Important functions are `rp1_set_addr`, `switch_create`, `ns_init_common`, `__ping_ipv4`, `__ping_ipv6`, `vxlan_flood_test`, `vxlan_fdb_add_del`, `vxlan_ping_test`, `test_ttl`, `test_tos`, and ECN helpers. Devices include `br1`, `vx1`, `br2`, `vx2`, `v1/v2`, `v3/v4`, and host interfaces `w2`.

## Control flow
The setup builds a local bridge and two remote namespace bridges over IPv6 VTEP addresses, then records remote MACs. Ping helpers install `tc flower` filters on router and switch egress paths to prove encapsulated packets traverse the router and decapsulated replies traverse the bridge.

## Dependencies
The script sources `lib.sh` and `tc_common.sh`. It uses `ip`, `bridge`, `tc`, `$MZ`, `ping_do`, `ping6_do`, `tc_check_at_least_x_packets`, `tc_rule_stats_get`, and IPv6 VXLAN options.

## Integration points
It integrates IPv6 underlay routing with an 802.1d bridge and tests both IPv4 and IPv6 overlay payloads. Wrapper scripts can override `VXPORT` and `ALL_TESTS`.

## Risks
Neighbor discovery noise is explicitly tolerated with high ping counts and packet thresholds. Hardware offload differences can affect `skip_sw`/`skip_hw` filter behavior and counter visibility.

## Test/build signals
Expected signals are successful pings, minimum `tc` packet counts on encapsulation and decapsulation filters, exact flood/unicast counter deltas, and correct ECN result counters or RX error increments.
