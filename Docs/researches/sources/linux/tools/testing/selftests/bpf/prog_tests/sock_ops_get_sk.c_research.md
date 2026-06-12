# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_ops_get_sk.c

## Purpose
This test checks regressions around sock_ops field access and `SOCK_OPS_GET_SK` when source and destination registers are the same or different. The companion BPF program targets a bug involving non-full TCP request sockets during handshake.

## Important APIs/data structures
The test uses `sock_ops_get_sk` skeleton BSS flags `null_seen`, `bug_detected`, `field_null_seen`, `field_bug_detected`, `diff_reg_null_seen`, and `diff_reg_bug_detected`. Programs are attached as `BPF_CGROUP_SOCK_OPS`.

## Control flow
`test_ns_sock_ops_get_sk()` joins a cgroup, loads the skeleton, and runs three subtests. Each calls `run_sock_ops_test()`, which attaches one sock_ops program, starts an IPv4 TCP server, connects a client to trigger the TCP handshake and `TCP_NEW_SYN_RECV` state, closes sockets, and detaches. The parent then checks that null was observed but no bug was detected.

## Dependencies
Dependencies include cgroup sock_ops attachment, IPv4 TCP loopback server helpers, generated skeleton code, and the kernel handshake path that produces request-socket states.

## Integration points
The file integrates cgroup sock_ops callbacks with real TCP handshakes and BPF-side state recording in BSS.

## Risks
If connection setup does not reach the intended transient state, the BPF-side null observation may not be set. Kernel verifier/JIT changes to register handling are the primary behavior under test.

## Test/build signals
Passing requires each attach/connect/detach sequence to succeed, each `*_null_seen` flag to be `1`, and each `*_bug_detected` flag to remain `0`.
