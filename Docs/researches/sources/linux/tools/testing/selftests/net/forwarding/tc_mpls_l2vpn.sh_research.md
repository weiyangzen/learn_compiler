# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_mpls_l2vpn.sh

## Purpose
This selftest validates Ethernet-over-MPLS forwarding built with tc actions. It checks that plain Ethernet traffic from H1 is encapsulated into MPLS between two logical label edge routers and decapsulated back to H2 for IPv4 and IPv6 reachability.

## Important APIs/Data Structures
`ALL_TESTS` contains `mpls_forward_eth`. The topology uses H1, H2, edge ports, and MPLS-facing ports. `ler1_create` and `ler2_create` install ingress qdiscs and filters using `mpls mac_push`, `vlan push_eth`, `vlan pop_eth`, `mpls pop protocol teb`, and `mirred egress redirect`.

## Control Flow
Setup initializes hosts, records MPLS port MACs, and programs both LER directions. The test sends IPv4 and IPv6 pings between H1 and H2 over the MPLS L2VPN path. After a software run, it conditionally reruns with offload flags if `tc_offload_check` succeeds.

## Dependencies
It sources `lib.sh` and depends on tc MPLS, VLAN Ethernet push/pop actions, mirred redirect, ping tools, and optional tc offload support.

## Integration Points
The file integrates tc actions into a full L2VPN datapath: Ethernet payload encapsulation, MPLS label switching semantics, outer Ethernet rewrite, decapsulation, and redirect back to the edge port.

## Risks
MAC address selection for outer Ethernet headers must match the peer MPLS port. MPLS action support and offload vary across kernels/drivers. Because no VRFs are created for LERs, accidental L3 routing should not be involved.

## Test/Build Signals
Signals are successful IPv4/IPv6 pings over the L2VPN and optional offload rerun status. There is no compilation step.
