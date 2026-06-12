# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_do_redirect.c

## Purpose
Validates XDP redirect/test-run behavior with live frames, veth feature flags, TC counting, maximum packet size, and index-based redirects across namespaces.

## Important APIs/Data Structures
Uses `test_xdp_do_redirect` and `xdp_dummy` skeletons, `struct udp_packet`, `struct xdp_md`, `bpf_test_run_opts`, `bpf_xdp_query`, `bpf_program__attach_xdp`, TC hook helpers, netns helpers, and constants such as `NUM_PKTS`, `MAX_PKT_SIZE`, and explicit veth ifindexes.

## Control Flow
`test_xdp_do_redirect()` builds a veth namespace, enables forwarding/GRO, validates XDP feature flags, loads the skeleton with rodata ifindexes, attaches a destination XDP counter and TC counter, runs the redirect program for 10000 live frames, checks XDP/TC counts, and tests maximum packet size. `test_xdp_index_redirect()` builds a three-namespace topology and pings through XDP redirect programs under no flag, driver, and skb modes.

## Dependencies
Depends on netns, veth, ethtool, IPv6 forwarding, TC, `network_helpers.h`, and the listed skeletons.

## Integration Points
Integrates XDP test-run live frames with veth xmit paths, TC ingress counting, feature discovery, XDP_TX/XDP_REDIRECT/XDP_PASS behavior, and namespace routing.

## Risks
Feature-flag assertions are kernel/driver-version sensitive. Packet counts depend on forwarding behavior, RCU flush timing, and exact BPF payload mutation.

## Test/Build Signals
Success includes expected veth feature masks before and after GRO, counts of 2 packets at XDP and `NUM_PKTS - 2` at TC, accepted maximum packet size and rejected one-byte-too-large size, plus successful ping through index redirects in all modes.
