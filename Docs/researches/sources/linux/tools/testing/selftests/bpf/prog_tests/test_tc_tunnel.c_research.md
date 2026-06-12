# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_tc_tunnel.c

## Purpose
This end-to-end test validates TC BPF tunnel encapsulation and decapsulation across many tunnel forms by comparing plain connectivity, BPF encapsulation with kernel decapsulation, and BPF encapsulation with BPF decapsulation.

## Important APIs/data structures
`struct subtest_cfg` describes each tunnel variant: eBPF tunnel type, iproute tunnel type, MAC tunnel type, IP family, extra argument callback, FOU/MPLS/GSO flags, tunnel endpoint addresses, program fds, and server fd. `struct connection` tracks accepted client/server sockets. The static `subtests_cfg[]` covers IPIP, IPIP6, IP6TNL, SIT, VXLAN, GRE/GRETAP/MPLS, UDP/FOU, and IPv6 UDP variants.

## Control flow
`test_tc_tunnel()` loads the skeleton, performs global namespace/veth setup, iterates configs, builds a subtest name, prepares addresses and program fds, configures namespace addresses, runs the staged connectivity test, then cleans the subtest. `run_test()` verifies baseline connectivity, attaches client egress encapsulation, optionally configures kernel decapsulation, validates connectivity, replaces with BPF decapsulation, and validates again.

## Dependencies
Dependencies include `test_tc_tunnel.skel.h`, `network_helpers.h`, `ip`, `tc`, `ethtool`, FOU, MPLS sysctls/routes, veth/netns support, and socket helpers.

## Integration points
The file integrates TC ingress/egress BPF programs with kernel tunnel devices and userspace socket traffic.

## Risks
This is environment-heavy: missing tunnel modules, FOU/MPLS support, sysctl permissions, or qdisc cleanup issues can fail unrelated subtests. GSO cases depend on MTU and offload settings.

## Test/build signals
Pass signals include successful baseline traffic, expected kernel decap behavior, successful BPF decap traffic, and per-subtest cleanup of qdisc, addresses, and tunnel devices.
