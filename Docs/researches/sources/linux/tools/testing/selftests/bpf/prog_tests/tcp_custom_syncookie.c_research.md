# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tcp_custom_syncookie.c

## Purpose
This file verifies a TC BPF program that handles TCP SYN and ACK packets for custom syncookie behavior. It creates loopback IPv4 and IPv6 TCP connections and checks that the attached TC program observes both handshake phases while application data still transfers correctly.

## Important APIs/data structures
`struct test_tcp_custom_syncookie_case` defines the family, socket type, address, and subtest name. `setup_netns()` unshares a network namespace, brings up loopback, and enables TCP ECN. `setup_tc()` creates a loopback clsact hook and attaches `skel->progs.tcp_custom_syncookie` through `bpf_tc_attach()`. The generated skeleton exposes BSS booleans `handled_syn` and `handled_ack`.

## Control flow
`test_tcp_custom_syncookie()` sets up the namespace, opens and loads the skeleton, attaches the TC program, and iterates IPv4 and IPv6 TCP cases. Each subtest clears BSS booleans, creates a server, connects a client, accepts the child socket, sends `"Hello World"` in both directions, and then checks that SYN and ACK handling flags are true. It deletes the loopback clsact qdisc and destroys the skeleton at the end.

## Dependencies
The test depends on `unshare(CLONE_NEWNET)`, `ip link`, `/proc/sys/net/ipv4/tcp_ecn`, loopback TC clsact support, libbpf TC APIs, `network_helpers.h`, `cgroup_helpers.h`, and `test_tcp_custom_syncookie.skel.h`.

## Integration points
It ties a TC ingress program on loopback to normal TCP server/client helpers. The integration signal is both successful bidirectional payload transfer and BPF-observed handshake state.

## Risks
The test mutates namespace TCP ECN state and deletes `tc qdisc del dev lo clsact` through `system()`. Cleanup is coarse and assumes this test owns the loopback clsact qdisc in its namespace. Failures before qdisc deletion may leave state until the namespace exits.

## Test/build signals
Passing requires namespace setup, skeleton load, TC attach, successful IPv4 and IPv6 stream connections, exact data echo checks, and true `handled_syn`/`handled_ack`. Build requires the generated syncookie skeleton and TC UAPI support.
