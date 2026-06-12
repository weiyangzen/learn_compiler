# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_flowtable.c

## Purpose
Tests `bpf_xdp_flow_lookup` behavior against nftables flowtable forwarding by sending UDP traffic through a namespace topology.

## Important APIs/Data Structures
Uses `xdp_flowtable` skeleton, nftables flowtable configuration, veth/dummy devices, `send_udp_traffic`, `bpf_program__attach_xdp`, and a `stats` BPF map keyed by zero.

## Control Flow
The test skips if `nft` is missing, creates TX/RX namespaces, configures forwarding, veth/dummy devices, nft flowtable and rule for UDP dport 12345, preloads neighbor entries, attaches the XDP flowtable lookup program, sends ten UDP packets from TX, then checks the stats map for at least `N_PACKETS - 2` successful lookups.

## Dependencies
Depends on `nft`, netns, veth/dummy devices, IPv4 forwarding, `network_helpers.h`, `bpf/btf.h`, and `xdp_flowtable.skel.h`.

## Integration Points
Integrates XDP flow lookup helper behavior with nftables flowtable state and namespace packet forwarding.

## Risks
External `nft` availability and flowtable support are required. UDP pacing and the `N_PACKETS - 2` threshold tolerate startup loss but still depend on forwarding timing.

## Test/Build Signals
Success is non-skipped nft availability, successful topology and XDP attach, UDP send success, and stats map value greater than or equal to eight.
