# Research: sources/linux/tools/testing/selftests/net/big_tcp.sh

## Purpose
This shell test validates IPv4 and IPv6 BIG TCP forwarding across a three-namespace client/router/server topology. It verifies large TCP packets traverse ingress conntrack and GRO/GSO settings under several offload combinations.

## Important APIs/Data Structures
It defines client, router, and server namespaces with IPv4/IPv6 endpoint/gateway addresses. Constants `MAX_SIZE=128000` and `CHK_SIZE=65535` configure large GRO/GSO sizes and packet-length counters. It uses `ip`, `tc flower action ct`, `ethtool`, `iptables`/`ip6tables`, `netserver`, and `netperf`.

## Control Flow
`setup()` creates namespaces, veth pairs, routes, BIG TCP size settings, router forwarding, ingress tc conntrack rules, and starts netserver. `do_test()` toggles client TSO, router GRO/GSO, and server GRO, counts oversized packets on router/server raw tables, runs netperf, and reports pass/fail by counter observation. `testup()` runs five combinations for IPv4 and IPv6.

## Dependencies
It requires root, netperf/netserver, iproute2 support for `gso_ipv4_max_size`, veth, ethtool, iptables/ip6tables, tc conntrack action, and IPv6.

## Integration Points
The top-level net Makefile runs it as a shell selftest. It targets kernel BIG TCP, netfilter, and offload interactions.

## Risks
External netperf tools and packet counters make this environment-sensitive. Cleanup assumes router-side veth deletion removes peer links and netserver can be killed.

## Test/Build Signals
Pass prints `PASS` rows for each offload combination plus `***v4 Tests Done***` and `***v6 Tests Done***`. Skip occurs if netperf or iproute BIG TCP support is missing.
