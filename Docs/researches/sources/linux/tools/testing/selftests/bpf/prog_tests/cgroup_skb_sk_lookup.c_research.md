# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_skb_sk_lookup.c

## Purpose
Tests socket lookup from cgroup skb ingress programs by comparing connection behavior for sockets created outside and inside the test cgroup.

## Important APIs/data structures
Uses `cgroup_skb_sk_lookup_kern.skel.h`, network helpers `start_server`, `connect_fd_to_fd`, and `connect_to_fd`, cgroup helper APIs, IPv6 TCP sockets, `bpf_program__attach_cgroup`, and BSS field `g_serv_port`.

## Control flow
The harness creates one TCP socket before joining the test cgroup, then loads and attaches the ingress lookup program. It starts an IPv6 TCP server, writes the server port into BSS, verifies the outside socket connection times out with `EINPROGRESS`, then creates an inside-cgroup client and verifies it connects and is accepted.

## Dependencies
Depends on cgroup helpers, network helpers, IPv6 TCP socket support, and the generated cgroup skb lookup skeleton.

## Integration points
Connects cgroup skb ingress processing to socket lookup helpers and user-space TCP connection behavior.

## Risks
Port setup and socket lifetime must line up with BPF-side lookup. The outside socket must be created before joining the cgroup so its cgroup ID differs.

## Test/build signals
Pass signals are successful skeleton load/attach, outside connection timing out with `EINPROGRESS`, inside connection success, and server-side accept success.
