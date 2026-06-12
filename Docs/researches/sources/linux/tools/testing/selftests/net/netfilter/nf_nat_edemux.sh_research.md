# Research: sources/linux/tools/testing/selftests/net/netfilter/nf_nat_edemux.sh

## Purpose
`nf_nat_edemux.sh` tests NAT source-port clash handling and early demux interactions for TCP redirects and DNAT. It ensures connections can still be established when source ports are constrained and redirected destinations collide.

## Important APIs/Data Structures
The script uses namespaces `ns1` and `ns2`, a TCP server on `192.168.1.1:5201`, source port range forced to `10000 10000`, iptables DNAT from `10.96.0.1:443` to `192.168.1.1:5201`, PREROUTING redirects from `5202` and `5203` to `5201`, and `conntrack --get` assertions.

## Control Flow
It builds a veth pair, starts a persistent server and connection, forces client source port reuse, verifies a DNAT connection to the virtual service, then adds redirect rules and opens two more connections to redirected ports. `check_ctstate()` confirms conntrack entries remain established for the original destination ports.

## Dependencies
It requires `socat`, `iptables`, `conntrack`, `ip`, namespaces, and TCP NAT support.

## Integration Points
The test combines iptables NAT rules with conntrack table inspection and live TCP sockets in separate namespaces.

## Risks
The script uses background sleeps/socat processes and fixed timing; listener readiness is checked, but established connection timing still depends on `busywait`. Cleanup kills tracked PIDs and deletes namespaces.

## Test/Build Signals
Pass messages report successful NAT-address connection and redirected-port service connection. Missing conntrack state or socat failure sets `ret=1`.
