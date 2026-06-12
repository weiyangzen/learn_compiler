# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/setget_sockopt.c

## Purpose
This test validates BPF cgroup sockopt and sock_ops interactions for setting/getting socket options across TCP, UDP, KTLS, bind-to-device, and nonstandard option access.

## Important APIs/data structures
- Global `skel` is `struct setget_sockopt *`; `cg_fd` is the joined cgroup fd.
- `create_netns()` creates a new netns, brings up loopback, and creates/up's a veth pair.
- `test_tcp()`, `test_udp()`, `test_ktls()`, and `test_nonstandard_opt()` exercise protocol-specific socket flows and check BSS counters.
- BSS counters include listen/connect/active/passive/socket_post_create/binddev/fin_wait1 counts.

## Control flow
The entry point joins a test cgroup, creates netns/veth state, opens the skeleton, fills rodata with veth name and ifindex, loads it, and attaches `skops_sockopt` plus `socket_post_create` to the cgroup. It then runs TCP and UDP tests for IPv6 and IPv4, KTLS tests for both families, and nonstandard getsockopt checks for both families. Each helper resets BSS, creates sockets through network helpers, and asserts BPF-side counters. The nonstandard option test attaches an extra cgroup getsockopt program and verifies `TCP_BPF_SOCK_OPS_CB_FLAGS` includes the expected state callback flag.

## Dependencies
Requires cgroup BPF, network namespace creation, `ip` command availability, loopback/veth setup, KTLS socket options, generated skeleton, and network helper functions.

## Integration points
The harness integrates cgroup attachments, sock_ops callbacks, getsockopt interception, socket lifecycle helpers, and rodata configuration for bind-device behavior.

## Risks
External `system("ip ...")` commands can fail if `iproute2` is unavailable or permissions are insufficient. KTLS support may vary by kernel config. Netns/cgroup cleanup must happen on failure paths.

## Test/build signals
Pass requires cgroup join, netns/veth creation, skeleton load/attach, expected BSS counters for TCP/UDP/KTLS, and callback flag retrieval through the getsockopt program.
