# Research: sources/linux/tools/testing/selftests/net/test_bridge_backup_port.sh

## Purpose
This shell selftest validates Linux bridge backup port and backup nexthop ID behavior for VXLAN-backed bridge ports. It confirms traffic redirects from a failed dummy switch port to a VXLAN backup port, that optional backup nexthop IDs select the expected VXLAN FDB destination, and that invalid nexthop IDs drop safely.

## Important APIs/Data Structures
- `TESTS` includes `backup_port`, `backup_nhid`, `backup_nhid_invalid`, `backup_nhid_ping`, and `backup_nhid_torture`.
- `setup_topo()` creates namespaces `sw1` and `sw2` connected by a veth underlay.
- `setup_sw_common()` builds a VLAN-filtering bridge, VLAN SVI, dummy `swp1`, external VXLAN `vx0`, and VLAN tunnel mapping.
- `tc_check_packets()` reads JSON tc filter packet counters with `jq`.
- `bridge_link_check()` checks bridge port state through JSON `bridge -d link`.
- Test functions configure `bridge link set dev swp1 backup_port vx0` and `backup_nhid`.

## Control Flow
The script checks root and tool prerequisites, verifies iproute2 supports `backup_nhid`, and runs each selected test from a clean topology. The basic `backup_port` case tracks egress packets from `swp1` and `vx0` while toggling carrier and administrative state. `backup_nhid` adds FDB nexthop groups and verifies whether remote VXLAN ingress matches the backup nexthop destination or a regular VXLAN FDB destination. `backup_nhid_invalid` tries nonexistent, blackhole, non-group, and IPv6 nexthops and checks VXLAN TX drops. `backup_nhid_ping` validates bidirectional ping when both VTEPs redirect through backup nexthops. The torture test sends continuous traffic while repeatedly deleting and replacing a nexthop group.

## Dependencies
Runtime dependencies include root privileges, `ip`, `bridge`, `tc`, `mausezahn`, `jq`, network namespaces, veth, dummy devices, VLAN filtering bridge, VXLAN external mode, FDB nexthops, and iproute2 bridge support for `backup_nhid`. It sources `lib.sh` for namespace cleanup and common result variables.

## Integration Points
The test directly exercises bridge port attributes and VXLAN FDB nexthop integration. It uses tc flower counters as its observation mechanism and bridge/iproute2 as both configuration API and feature probe.

## Risks
The tests rely on exact tc packet counter values, so stray traffic in the namespaces would cause false failures. Several steps use sleeps or busywaits for bridge state transitions. The torture case is considered successful if the system does not crash after 30 seconds, so it is more of a regression smoke test than a deterministic functional check.

## Test/Build Signals
There is no compile step. Passing output reports individual `[ OK ]` lines and final `Tests failed: 0`. Skip signals are emitted for missing root, tools, or old bridge utility support.
