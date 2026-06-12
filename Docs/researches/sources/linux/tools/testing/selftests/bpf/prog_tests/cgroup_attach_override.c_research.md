# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_attach_override.c

## Purpose
Tests cgroup skb override semantics between parent and child cgroups using allow and drop programs.

## Important APIs/data structures
Uses raw cgroup skb programs returning a fixed verdict, `bpf_test_load_program`, `bpf_prog_attach`, `bpf_prog_detach`, `test__join_cgroup`, and `PING_CMD` as the observable packet result.

## Control flow
The serial test attaches a drop program to `/foo` with override, observes ping failure in parent and child, attaches allow to `/foo/bar` to override the parent, verifies ping success, detaches and reattaches in different orders, then checks invalid combinations of exclusive and override attachment.

## Dependencies
Depends on cgroup helper setup via `test__join_cgroup`, `ping`, and cgroup skb egress attach support.

## Integration points
Exercises inheritance and override resolution for cgroup skb programs in a small two-level hierarchy.

## Risks
Ping result is the only runtime signal, so network environment failures can resemble attach semantic failures. Some attach attempts intentionally expect failure.

## Test/build signals
Pass signals are expected ping success/failure after each attach/detach step and expected failures for conflicting attach modes or double detach.
