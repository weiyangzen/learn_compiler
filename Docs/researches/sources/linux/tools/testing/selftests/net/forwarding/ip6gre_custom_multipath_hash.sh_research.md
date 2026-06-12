# Research: sources/linux/tools/testing/selftests/net/forwarding/ip6gre_custom_multipath_hash.sh

## Purpose
This selftest validates custom multipath hashing for IPv6 GRE underlay routes carrying IPv4 and IPv6 overlay traffic. It confirms IPv6 underlay ECMP can hash on selected inner packet fields.

## Important APIs and Data Structures
The topology mirrors the IPv4 GRE custom hash test but uses `ip6gre` tunnels with IPv6 underlay endpoint addresses. `custom_hash_test` observes `tc` counters on VLAN IDs 111 and 222. `custom_hash_v4` varies inner IPv4 fields while setting `net.ipv6.fib_multipath_hash_fields`; `custom_hash_v6` varies inner IPv6 fields including flow label. `custom_hash` enables `net.ipv6.fib_multipath_hash_policy=3`.

## Control Flow
Setup creates overlay host networks, IPv6 underlay links, `ip6gre` tunnel devices `g1` and `g2`, multipath IPv6 routes between tunnel endpoints, VLAN path counters, and forwarding. Ping tests validate IPv4 and IPv6 overlay connectivity. Custom hash tests set one inner-field mask at a time, send traffic with either that field varied or another field varied, measure path deltas, and assert balanced or unbalanced distribution.

## Dependencies
It sources `lib.sh` and requires ip6gre support, IPv6 multipath route support, VRFs, VLANs, `tc flower`, mausezahn, `bc`, ping6 flow labels, and sysctl helpers.

## Integration Points
The file combines IPv6 GRE encapsulation with the IPv6 FIB custom multipath hash policy and complements `gre_custom_multipath_hash.sh`.

## Risks
The controlling sysctls are IPv6 underlay sysctls even for IPv4 overlay traffic, so kernel behavior must expose inner fields through that path. Counter noise and neighbor table pressure can affect balance checks.

## Test/Build Signals
Passing indicates IPv6 GRE underlay ECMP honors configured inner source/destination, port, and flow-label hash fields.
