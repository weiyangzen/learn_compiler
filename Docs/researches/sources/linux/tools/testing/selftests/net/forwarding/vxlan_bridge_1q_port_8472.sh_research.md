# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472.sh

## Purpose
Runs the VLAN-aware IPv4 VXLAN bridge test on UDP port 8472 with only basic IPv4 ping coverage.

## Important APIs/data structures
The file sets `VXPORT=8472`, replaces `ALL_TESTS` with `ping_ipv4`, and sources `vxlan_bridge_1q.sh`. It relies completely on the base script for `br1`, VLAN interfaces, `vx10`, `vx20`, namespace topology, and cleanup.

## Control flow
Variable overrides are evaluated before the source statement. Loading the base script then performs setup and executes `test_all`, which sees the wrapper-provided test list and port.

## Dependencies
Inherited dependencies include `lib.sh`, `ip`, `bridge`, `tc`, `vlan_create`, ping helpers, and the forwarding selftest harness. The relative source path must resolve correctly.

## Integration points
It gives focused coverage that VLAN-aware VXLAN devices can use the historic/nondefault port 8472 for the base IPv4 connectivity path.

## Risks
The test excludes flood, unicast, PVID, and learning coverage, so it is a shallow compatibility check. Any source-time behavior change in the base script affects this wrapper.

## Test/build signals
Success is indicated by `ping_ipv4` passing and the base log reporting UDP port 8472.
