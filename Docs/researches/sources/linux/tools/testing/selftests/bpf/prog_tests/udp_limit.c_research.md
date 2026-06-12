# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/udp_limit.c

## Purpose
This file validates cgroup BPF programs that enforce a limit of one UDP socket per cgroup and update release accounting when the socket closes.

## Important APIs/data structures
The entry point is `test_udp_limit()`. It uses generated `udp_limit.skel.h`, `test__join_cgroup()`, `bpf_program__attach_cgroup()`, and BSS fields `invocations` and `in_use`.

## Control flow
The test joins a `/udp_limit` cgroup, loads the skeleton, attaches `sock` and `sock_release` programs to the cgroup, opens one UDP socket successfully, verifies the second UDP socket fails, closes the first socket, opens another one successfully, then checks expected BPF invocation and in-use counts. Cleanup closes sockets, destroys the skeleton, and closes the cgroup FD.

## Dependencies
Dependencies include cgroup setup support in the selftest framework, cgroup BPF attach support for socket create/release hooks, UDP sockets, and the generated skeleton.

## Integration points
The file integrates cgroup membership, BPF cgroup hooks, and normal `socket(AF_INET, SOCK_DGRAM)` behavior. It uses userspace socket creation attempts as triggers for BPF policy.

## Risks
The test assumes cgroup join and cgroup BPF attach are permitted. If a failed second socket leaves unexpected kernel-side accounting, `in_use` or invocation counts will expose it. Cleanup must close `fd1` before skeleton destruction to trigger release behavior predictably.

## Test/build signals
Pass requires cgroup join, skeleton load, both cgroup attaches, first socket success, second socket failure, reopened socket success, `invocations == 4`, and `in_use == 1`.
