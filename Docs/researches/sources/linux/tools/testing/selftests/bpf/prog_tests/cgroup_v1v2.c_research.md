# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_v1v2.c

## Purpose
Tests that a cgroup connect4 BPF policy still drops IPv4 TCP connects when the process is in cgroup v2 alone and when cgroup v1 classid state is also active.

## Important APIs/data structures
Uses `connect4_dropper` skeleton, `bpf_program__attach_cgroup`, `test__join_cgroup`, classid helpers, and network helper sockets. The BPF `.bss` `port` selects the server port to deny.

## Control flow
The test first proves normal connectivity to an IPv4 server. It then joins `/connect_dropper`, starts another server, and calls `run_test` twice: once without classid and once after classid setup. `run_test` loads the skeleton, writes the server port, attaches the connect hook, optionally joins classid, and expects `connect_to_fd_opts` to fail with `EPERM`.

## Dependencies
Requires cgroup helpers, classid cgroup v1 support, IPv4 loopback networking, and the generated dropper skeleton.

## Integration points
Connects cgroup v2 attach behavior with legacy net_cls/classid environment handling.

## Risks
Environment cleanup is important because classid state can leak across tests.

## Test/build signals
Passing signal is baseline connection success followed by `EPERM` under both cgroup modes.
