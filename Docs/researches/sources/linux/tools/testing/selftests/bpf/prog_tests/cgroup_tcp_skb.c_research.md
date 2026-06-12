# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_tcp_skb.c

## Purpose
Validates cgroup skb ingress/egress filters for IPv6 TCP lifecycle traffic. It checks that SYN, ACK, FIN, and close-state transitions are observed when client/server sockets are inside or outside a test cgroup.

## Important APIs/data structures
Uses `cgroup_tcp_skb` skeleton programs, `bpf_program__attach_cgroup`, `bpf_link`, cgroup helper APIs, and network helpers such as `start_server`, `connect_fd_to_fd`, and `get_socket_local_port`. BSS fields `g_sock_port`, `g_packet_count`, `g_sock_state`, and `g_unexpected` are the observed data channel.

## Control flow
`test_cgroup_tcp_skb` opens the skeleton, creates `/test_cgroup_tcp_skb`, then runs four scenarios. Each installs a matching ingress/egress pair, creates traffic with either `talk_to_cgroup` or `talk_to_outside`, closes one side with `close_connection`, and asserts final BSS state.

## Dependencies
Depends on cgroup v2 setup, IPv6 loopback sockets, generated skeleton/header files, and timing-sensitive packet observation.

## Integration points
Integrates cgroup attach points with socket setup helpers and BPF-side TCP state tracking.

## Risks
ACK/FIN observation uses sleeps and packet-count polling, so slow or noisy kernels can create flakiness.

## Test/build signals
Success is zero unexpected packets plus expected `CLOSED` or `TIME_WAIT` states. Build requires the `cgroup_tcp_skb` BPF object and generated skeleton.
