# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tcp_hdr_options.c

## Purpose
This file tests BPF sockops programs that parse and write TCP header options across established connections, syncookie handshakes, TCP Fast Open, FIN handling, and miscellaneous callback behavior. It validates both option payloads and socket-stage bookkeeping stored in BPF maps and BSS.

## Important APIs/data structures
The test uses `struct bpf_test_option`, `struct hdr_stg`, and `struct linum_err` from `test_tcp_hdr_options.h`. `struct sk_fds` tracks server, active, and passive sockets plus local ports. Generated skeletons `test_tcp_hdr_options` and `test_misc_tcp_hdr_options` expose sockops programs, maps `hdr_stg_map` and `lport_linum_map`, BSS option snapshots, and data fields `test_kind`/`test_magic`. Cgroup attachment uses `bpf_program__attach_cgroup()` and `test__join_cgroup()`.

## Control flow
`test_tcp_hdr_options()` loads both skeletons, joins a cgroup, then runs six subtests in fresh network namespaces. Connection helpers create IPv6 loopback TCP connections, optionally through Fast Open. Each scenario prepares expected outbound/inbound option structures, sets sysctls such as `tcp_syncookies` or `tcp_fastopen`, attaches the appropriate cgroup sockops program, drives a connection, shuts down both sides, and checks inherited callback flags, header-stage map entries, option snapshots, and per-port error maps. `misc()` sends two data packets and checks counts for SYN, data, pure ACK, FIN, hardware timestamp, and nodelay validation behavior. `reset_test()` clears BSS and error map state after each subtest.

## Dependencies
The test depends on cgroup sockops support, IPv6 loopback, network namespace creation, `ip link`, TCP syncookie and fastopen sysctls, `network_helpers.h`, `cgroup_helpers.h`, and both generated skeletons.

## Integration points
It integrates BPF sockops callbacks with real TCP connection establishment, FIN shutdown, Fast Open data, syncookie mode, BPF maps keyed by socket fd/local port, and cgroup attachment. It uses user-space expectations to verify options written by one side are parsed by the other.

## Risks
The test mutates TCP sysctls inside newly unshared network namespaces and assumes loopback is up for each subtest. Some ACK counts are intentionally tolerant because delayed ACK timing varies. Failure before `reset_test()` can leave BPF map entries for the next subtest, though the subtest loop calls reset after each run.

## Test/build signals
Passing requires skeleton loads, cgroup join, successful per-subtest namespace setup, cgroup links, exact option/memory comparisons, no `lport_linum_map` errors, and expected misc counters. Build requires the TCP header option helper header and generated skeletons.
