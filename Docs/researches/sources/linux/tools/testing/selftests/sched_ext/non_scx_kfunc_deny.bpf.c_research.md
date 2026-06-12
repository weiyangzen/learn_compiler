# Research: sources/linux/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.bpf.c

## Purpose
Negative verifier fixture that attempts to call a sched_ext kfunc from a non-sched_ext BPF program type.

## Important APIs/Data Structures
Declares `scx_bpf_kick_cpu()` as a ksym and implements TCP congestion-control BPF callbacks including `tcp_ca_ssthresh`, `tcp_ca_cong_avoid`, and `tcp_ca_undo_cwnd`.

## Control Flow
The TCP congestion-control program calls `scx_bpf_kick_cpu(0, 0)` from `ssthresh`, which should be denied because sched_ext kfuncs are not available to that program type.

## Dependencies
Depends on BPF verifier kfunc access rules and TCP congestion-control BPF program section semantics.

## Integration Points
Paired with `non_scx_kfunc_deny.c`, which expects skeleton load failure.

## Risks
If verifier error reason changes, this broad negative check still passes as long as load fails; if permissions change, the test will catch an unexpected load success.

## Test/Build Signals
Expected signal is load rejection.
