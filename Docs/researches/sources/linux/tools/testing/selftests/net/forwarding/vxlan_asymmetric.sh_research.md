# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_asymmetric.sh

## Purpose
Exercises an IPv4 asymmetric VXLAN routing setup with two VLAN-backed L2 VNIs, local and remote hosts, and SVIs in `vrf-green`. It verifies host reachability across local/local, local/remote same-VLAN, and inter-VLAN paths, plus ARP decapsulation and ARP suppression behavior.

## Important APIs/data structures
Key shell entry points are `hx_create`, `switch_create`, `spine_create`, `ns_switch_create`, `macs_populate`, `macs_initialize`, `ping_ipv4`, `arp_decap`, and `arp_suppression`. The topology uses bridges, VLAN devices, macvlan gateway interfaces with `00:00:5e:00:01:01`, VXLAN devices `vx10`/`vx20`, VRFs, permanent neighbor entries, and static/external-learn FDB entries.

## Control flow
`setup_prepare` maps six physical test interfaces, enables VRF and forwarding support, creates local hosts and switch, adds a veth underlay to `ns1`, builds the spine VRF, and seeds MAC/neighbor state. `tests_run` executes `ping_ipv4`, `arp_decap`, and `arp_suppression`; `trap cleanup EXIT` tears down namespace, spine, switch, hosts, forwarding, and VRF state.

## Dependencies
The script sources `lib.sh`, requires `$ARPING`, and relies on `ip`, `bridge`, `tc`, `sysctl`, `ping_test`, `in_ns`, `mac_get`, `tc_rule_stats_get`, and forwarding selftest harness variables such as `NETIFS`.

## Integration points
It integrates bridge VLAN filtering with routed SVI behavior, VXLAN FDB programming, neighbor suppression, and namespace-based remote VTEP emulation. It also validates interaction with hardware offload paths through bridge/VXLAN constructs that may be offloaded.

## Risks
State is sensitive to cleanup ordering, duplicate anycast gateway MACs, stale neighbor/FDB entries, and `rp_filter` sysctls. ARP suppression counters depend on `tc` filters in `ns1` and can be noisy if previous qdiscs remain.

## Test/build signals
Success is reported through kselftest `log_test` results and final `$EXIT_STATUS`. Packet-level signals include successful pings, ARP request counter deltas on `vx10`, and restored neighbor entries after decapsulation testing.
