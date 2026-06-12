# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sk_storage_tracing.c

## Purpose
This serial selftest validates BPF socket local storage from tracing programs. It checks that tracing hooks can create/update/delete per-socket storage across TCP lifecycle states and that storage records capture the current process identity and task command.

## Important APIs/data structures
`struct sk_stg` mirrors socket-storage values with `pid`, `last_notclose_state`, and `comm`. The global `test_sk_storage_tracing` skeleton provides `sk_stg_map`, `del_sk_stg_map`, and BSS fields such as `task_comm`. `test_sk_storage_trace_itself` is expected to fail loading and acts as a negative verifier signal.

## Control flow
`serial_test_sk_storage_tracing()` records the current PID, confirms the self-tracing skeleton cannot load, then loads and attaches the real tracing skeleton. `do_test()` creates an IPv6 TCP listener, connects a client, writes the active socket FD into `del_sk_stg_map`, accepts the passive side, performs half-close reads to drive TCP states, verifies deletion from `del_sk_stg_map`, and checks storage for listener, active, and passive sockets. `check_sk_stg()` reads storage by socket FD and compares expected TCP state, PID, and task command.

## Dependencies
The test depends on libbpf, BPF socket local storage, tracing attachment support, TCP state constants such as `BPF_TCP_LISTEN`, network helper functions, and loopback IPv6 availability.

## Integration points
It connects tracing BPF programs, socket storage maps, and userspace TCP lifecycle orchestration. The negative `test_sk_storage_trace_itself` skeleton integrates verifier coverage into the same user test.

## Risks
The test is timing and lifecycle sensitive: TCP shutdown sequencing must produce the expected `FIN_WAIT2` and `LAST_ACK` observations. A failure can come from tracing attach issues, storage cleanup, unexpected process command values, or TCP state behavior changes.

## Test/build signals
Passing requires the negative skeleton load to return null, the tracing skeleton to attach, `del_sk_stg_map` lookup to fail after expected deletion, and all three sockets' storage records to match expected state, PID, and command. The test is serial because tracing/storage state is global enough to conflict with parallel runs.
