# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_xdp_veth.c

## Purpose
This file tests native XDP forwarding, broadcast redirect, exclude-ingress behavior, and devmap egress program behavior over a three-veth, four-namespace topology.

## Important APIs/data structures
`struct veth_configuration` describes each local/remote veth pair, namespace, redirect successor, and remote IP. `struct net_configuration` groups the topology, and `struct prog_configuration` maps local/remote BPF program names and attach flags. Skeletons include `xdp_dummy`, `xdp_redirect_map`, `xdp_redirect_multi_kern`, and `xdp_tx`.

## Control flow
`create_network()` creates unique namespaces, veth pairs, remote addresses, and links. `attach_programs_to_veth_pair()` finds named programs across loaded objects and attaches them to local and remote veths, switching namespaces for remote attaches. `xdp_veth_redirect()` configures a ring redirect map and pings from veth11 to veth33. `xdp_veth_broadcast_redirect()` fills devmap and flag maps, pings a neighbor, and checks receive counters. `xdp_veth_egress()` configures devmap egress programs and verifies stored destination MACs.

## Dependencies
Dependencies include `ip`, netns/veth privileges, XDP attach support in default/DRV/SKB modes, devmap support, ICMP ping, and generated skeletons.

## Integration points
The exported entries `test_xdp_veth_redirect()`, `test_xdp_veth_broadcast_redirect()`, and `test_xdp_veth_egress()` run mode/flag combinations through real network traffic and BPF maps.

## Risks
Driver-mode XDP support may be unavailable for veth on some kernels, causing mode-specific failures. Cleanup relies on namespace deletion after each scenario.

## Test/build signals
Pass requires skeleton load, network creation, XDP attaches, map updates/lookups, ping success, expected broadcast counters, and expected magic-MAC observations.
