# Research: sources/linux/tools/testing/selftests/net/test_bridge_neigh_suppress.sh

## Purpose
This shell selftest validates bridge neighbor suppression for VXLAN ports, including ARP, IPv6 Neighbor Solicitation, unicast neighbor requests, and per-port/per-VLAN suppression controls.

## Important APIs/Data Structures
- `TESTS` includes ARP, unicast ARP, NS, unicast NS, per-VLAN ARP, and per-VLAN NS cases.
- `setup_topo()` creates host namespaces `h1`, `h2` and switch namespaces `sw1`, `sw2`.
- `setup_host_common()` creates VLAN subinterfaces `eth0.10` and `eth0.20` with IPv4 and IPv6 addresses.
- `setup_sw_common()` creates a VLAN-filtering bridge, VLAN devices, VXLAN external device, default VXLAN FDB entries, and VNI tunnel mappings.
- `tc_check_packets()` verifies whether ARP/NS frames egress `vx0`.
- `icmpv6_header_get()` builds a raw ICMPv6 NS payload for unicast NS injection with `mausezahn`.

## Control Flow
After root/tool/iproute2 feature checks, each selected test starts from a clean four-namespace topology. The port-level ARP and NS cases first prove requests cross VXLAN without suppression, then enable `neigh_suppress`, add FDB and neighbor entries, and verify requests stop egressing `vx0` while replies still work, even when the remote host interface is down. Unicast ARP and NS cases verify that targeted requests still reach the remote host and produce replies when suppression is enabled.

The per-VLAN tests enable `neigh_vlan_suppress`, selectively toggle `bridge vlan set ... neigh_suppress` for VLAN 10, compare packet counters for VLAN 10 and 20, then show how port-level suppression interacts when per-VLAN suppression is disabled.

## Dependencies
Runtime dependencies include root privileges, `ip`, `bridge`, `tc`, `arping`, `ndisc6`, `jq`, `mausezahn`, network namespaces, veth, bridge VLAN filtering, VXLAN external mode, and iproute2 support for `neigh_vlan_suppress`. IPv6 DAD is disabled through sysctls for stability.

## Integration Points
The script targets bridge neighbor suppression in the bridge/VXLAN data path. It integrates userspace neighbor entries (`ip neigh`), bridge FDB entries, bridge link/VLAN attributes, and packet-level tc flower observations.

## Risks
Expected tc packet counts are exact and can be disturbed by unexpected ARP/ND traffic. The tests use sleeps after topology setup and depend on userspace tools' exit codes (`arping` and `ndisc6`) for reply behavior. Raw ICMPv6 checksum constants in unicast NS cases are tied to the fixed addresses in the script.

## Test/Build Signals
There is no compile step. Passing output shows `[ OK ]` for each subcheck and final zero failures. Skip signals are emitted when privileges, required tools, or iproute2 per-VLAN neighbor suppression support are missing.
