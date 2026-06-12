# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_sock_addr.c

## Purpose
This file verifies allowed return-code ranges for `BPF_PROG_TYPE_CGROUP_SOCK_ADDR` attach points. It checks IPv4, IPv6, and Unix-domain variants for recvmsg, sendmsg, getpeername, getsockname, bind, and connect hooks.

## Important APIs/Data Structures
Every program takes `struct bpf_sock_addr *ctx` and returns a constant. The file uses `SEC("cgroup/...")` sections, `__success`, `__failure`, and precise `__msg` expectations. It includes `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `bpf_sockopt_helpers.h`, and `bpf_misc.h`.

## Control Flow
The control flow is intentionally minimal: each function immediately returns a constant value. For recvmsg, getpeername, and getsockname hooks, only return value `1` is accepted. For sendmsg and connect hooks, values `0` and `1` are accepted while `2` is rejected. For bind hooks, values `0` through `3` are accepted while `4` is rejected.

## Dependencies
The tests depend on the verifier's attach-type-specific return-code policy for cgroup socket address programs. The Unix-domain section names depend on harness support for `recvmsg_unix`, `sendmsg_unix`, `getpeername_unix`, `getsockname_unix`, and `connect_unix`.

## Integration Points
This is a direct integration point between verifier exit-state checking and cgroup socket address attach types. It does not exercise runtime socket operations; it ensures the verifier rejects invalid `R0` ranges at program load.

## Risks
Return-code semantics are policy-level behavior, so kernel changes to hook return contracts require synchronized updates here. Because tests use constants, they are simple but can miss range-analysis bugs involving non-constant returns.

## Test/Build Signals
Success cases should load with no verifier error. Failure cases should reject with messages stating the final `R0` signed min/max and the expected allowed range, for example `[1, 1]`, `[0, 1]`, or `[0, 3]`.
