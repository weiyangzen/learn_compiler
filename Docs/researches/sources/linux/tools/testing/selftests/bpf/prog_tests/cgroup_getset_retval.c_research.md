# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_getset_retval.c

## Purpose
Tests cgroup socket hooks that get and set return values for `setsockopt` and `getsockopt`, including legacy reject behavior and exposed hook support.

## Important APIs/data structures
Uses skeletons `cgroup_getset_retval_setsockopt`, `cgroup_getset_retval_getsockopt`, and `cgroup_getset_retval_hooks`; `bpf_program__attach_cgroup`; `setsockopt`; `getsockopt`; BSS fields `invocations`, `assertion_error`, `retval_value`, and `ctx_retval_value`; and an `exposed_hook` table generated from `cgroup_getset_retval_hooks.h`.

## Control flow
The main test joins a cgroup and starts a UDP server socket. Subtests attach ordered programs that set, read, override, clear, or legacy-reject retval state, then call socket options and assert syscall errno, BPF-observed retval, and invocation counts. The exposed-hooks subtest loads each hook program individually and checks expected load errors.

## Dependencies
Depends on cgroup helpers, network helpers, socket option hooks, generated skeletons, and page size being passed into BSS.

## Integration points
Validates kernel contracts for BPF retval propagation between multiple cgroup programs and socket syscalls.

## Risks
Ordering of attached programs is central to expected results. Legacy reject compatibility and errno synchronization are subtle and regression-prone.

## Test/build signals
Pass signals are exact errno values (`EUNATCH`, `EISCONN`, `EPERM`, `EOPNOTSUPP`), exact invocation counts, no BPF-side assertion errors, and expected hook load return values.
