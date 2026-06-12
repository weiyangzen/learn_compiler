# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_ipv6.sh

## Purpose
Tests a VLAN-aware 802.1q VXLAN bridge over an IPv6 underlay while carrying IPv4 and IPv6 traffic on VLANs 10 and 20. It covers ping paths, flooding, unicast FDB steering, PVID changes, and reconfiguration.

## Important APIs/data structures
Key functions are `switch_create`, `ns_init_common`, `reapply_config`, `__ping_ipv4`, `__ping_ipv6`, `vxlan_flood_test`, `vxlan_fdb_add_del`, `test_unicast`, and `test_pvid`. The script uses `vx10`/`vx20`, VLAN subinterfaces on hosts and namespace endpoints, `br1`/`br2`, IPv6 underlay routes, and `tc flower` counters.

## Control flow
Setup builds local VLAN hosts, IPv6 underlay routing through `rp1/rp2`, and two remote namespace VTEPs. Ping tests prove encapsulation and decapsulation paths using `tc_check_at_least_x_packets`; flood and unicast tests use per-VLAN counter arrays.

## Dependencies
The script sources `lib.sh` and `tc_common.sh`, and uses `ip`, `bridge`, `tc`, `$MZ`, `ping_do`, `ping6_do`, `vlan_create`, and forwarding harness helpers.

## Integration points
It integrates VLAN filtering with IPv6 VXLAN underlay behavior and validates that both IPv4 and IPv6 inner payloads remain VLAN-isolated. Port wrappers override its `VXPORT` and `ALL_TESTS`.

## Risks
Neighbor discovery can add noise, so ping tests use larger packet counts. The script does not include the learning tests present in the IPv4 1q base, reducing coverage for IPv6-underlay learning behavior.

## Test/build signals
Success is visible through ping logs, `tc` egress filter thresholds, exact flood/unicast deltas, PVID toggle outcomes, and final `$EXIT_STATUS`.
