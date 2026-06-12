# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_redirect.c

## Purpose
This file tests TC BPF redirect helpers and timestamp propagation across multi-namespace topologies. It builds `src <-> fwd <-> dst` networks with veth or netkit devices and validates `bpf_redirect_peer()`, `bpf_redirect_neigh()`, `bpf_fib_lookup()`-based forwarding, L3 TUN relay behavior, and delivery-time/timestamp handling.

## Important APIs/data structures
`struct netns_setup_result` stores device mode and ifindexes for endpoint and forwarding interfaces. The file uses generated skeletons `test_tc_neigh_fib`, `test_tc_neigh`, `test_tc_peer`, and `test_tc_dtime`. TC setup goes through `bpf_tc_hook`, `bpf_tc_opts`, `qdisc_clsact_create()`, and `xgress_filter_add()`. Namespace and device setup uses `netns_new()`, `open_netns()`, shell `ip` commands, rtnetlink netkit creation, TUN ioctls, and sysctl writes. Timestamp paths use `SO_TIMESTAMPNS`, `SO_TXTIME`, `SCM_TXTIME`, and `TCP_TX_DELAY`.

## Control flow
`test_tc_redirect()` creates a worker thread so namespace changes remain isolated. The worker deletes stale namespaces, then runs subtests through `RUN_TEST()`, which creates namespaces, links/routes, runs a scenario, and deletes namespaces. Redirect-peer and redirect-neigh scenarios load the relevant skeleton in `NS_FWD`, attach ingress redirect programs and egress checker programs to forwarding devices, toggle kernel forwarding, then run IPv4/IPv6 TCP and ping checks. The peer-L3 scenario adds a TUN tunnel between source and forwarding namespaces and relays packets in a child process. The dtime scenario attaches host and forwarding TC programs in all namespaces, holds a timestamp-enabled socket, tests BPF-forwarded and kernel-forwarded TCP/UDP paths, and validates BSS timestamp counters/errors.

## Dependencies
The test requires network namespace support, veth, optional netkit, `/dev/net/tun`, `ip`, ping tools, clsact qdisc support, TC BPF support, relevant BPF helpers, and privileges to create namespaces/devices and write forwarding sysctls. It also depends on `network_helpers.h`, `netlink_helpers.h`, and the four generated skeletons.

## Integration points
It is a high-level integration suite for BPF TC programs interacting with Linux routing, neighbor tables, namespace switching, timestamping, and userspace socket traffic. It uses both libbpf TC APIs and shell-provisioned network state and validates actual connectivity rather than only attach/query state.

## Risks
The test uses fixed namespace/device names and mutates global or namespace-local sysctls. Failures can leave namespaces, qdiscs, TUN devices, or a relay child behind, though cleanup tries to delete namespaces and kill the child. Timing-sensitive timestamp checks depend on clocks, socket timestamp enablement, and a retry loop. The topology assumes specific route/neigh behavior and may vary across kernels or missing optional device support.

## Test/build signals
Passing signals include successful namespace/link setup, skeleton loads, TC attaches, IPv4/IPv6 TCP and ping connectivity, expected timestamp counters without BPF-reported errors, and clean worker-thread completion. Build requires all generated skeletons and UAPI headers for TUN, timestamp, sysctl, and netkit-related constants.
