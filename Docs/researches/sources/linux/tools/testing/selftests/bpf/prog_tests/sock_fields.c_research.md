# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_fields.c

## Purpose
This serial test verifies BPF access to `struct bpf_sock`, `struct bpf_tcp_sock`, cgroup IDs, and socket local storage counters from cgroup ingress/egress programs. It exercises a complete IPv6 TCP connection and checks observed socket/tcp fields against expected loopback behavior.

## Important APIs/data structures
Important data includes `struct bpf_spinlock_cnt`, cgroup path constants, global socket addresses `srv_sa6` and `cli_sa6`, skeleton maps `linum_map`, `sk_pkt_out_cnt`, and `sk_pkt_out_cnt10`, and skeleton BSS snapshots of listener/server/client `bpf_sock` and `bpf_tcp_sock` values.

## Control flow
`serial_test_sock_fields()` unshares a netns, creates parent and child cgroups, loads the skeleton, attaches egress, ingress, and destination-port reader programs to the child cgroup, stores map FDs, and calls `test()`. `test()` starts an IPv6 listener on a fixed port, connects, accepts, initializes socket storage, sends two packets from server to client, performs shutdown handshakes, and then calls `check_sk_pkt_out_cnt()` and `check_result()`. The check functions compare packet counters, socket address/state fields, TCP counters, and cgroup IDs.

## Dependencies
Dependencies include cgroup v2 selftest helpers, netns creation with loopback up, IPv6 TCP, BPF cgroup skb hooks, socket local storage with spin locks, and the generated `test_sock_fields` skeleton.

## Integration points
The file integrates traffic generation with BPF cgroup programs that snapshot socket/tcp metadata into BSS and maps. It also verifies parent/child cgroup ID observation across the cgroup hook path.

## Risks
The test is sensitive to TCP accounting details such as `snd_cwnd`, segment counts, byte counters, and socket states. Coalescing is controlled with `MSG_EOR`, but kernel TCP behavior changes can still affect counters. It also requires privileges for netns and cgroup setup.

## Test/build signals
Passing requires successful netns/cgroup setup, program attachments, expected packet-out counter increases in storage maps, zero failure line for `read_sk_dst_port`, matching IPv6 loopback addresses/ports, expected TCP counters, and matching parent/child cgroup IDs.
