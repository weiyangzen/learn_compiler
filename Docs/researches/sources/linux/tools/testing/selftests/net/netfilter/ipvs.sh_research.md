# Research: sources/linux/tools/testing/selftests/net/netfilter/ipvs.sh

## Purpose
`ipvs.sh` is an end-to-end IPVS selftest for direct routing, NAT, and tunnel forwarding modes. It verifies that a client can reach a virtual service and that payload bytes arrive unchanged at the real server.

## Important APIs/Data Structures
The test uses namespaces `ns0`, `ns1`, `ns2`; bridge `br0`; veth links between all roles; virtual IP `207.175.44.110`; client/gateway/director/real-server addresses; port `8080`; random input/output files; `ipvsadm`; and `socat`.

## Control Flow
`run_tests()` repeats cleanup/setup for each mode. `test_dr()` configures direct routing with VIP on director and real server loopbacks plus ARP suppression. `test_nat()` configures IPVS masquerading and routes the real server through the director. `test_tun()` configures IPIP tunnel mode with `tunl0`. Each mode starts a server, connects from the client to the VIP, and compares input/output files.

## Dependencies
It requires the `ip_vs` module or sysctl directory, `ipvsadm`, `socat`, bridge/veth/IPIP support, and root privileges.

## Integration Points
The script exercises IPVS service and real-server programming through `ipvsadm` in `ns1`, with namespace topology providing client and real-server paths.

## Risks
ARP behavior in direct routing mode is explicitly tuned; missing sysctl support can cause false failures. Tunnel mode depends on `ipip` and `tunl0` availability inside namespaces.

## Test/Build Signals
Each mode contributes to an error count. A complete pass prints `ipvs.sh: PASS`; any mode failure prints `ipvs.sh: FAIL` and exits `1`.
