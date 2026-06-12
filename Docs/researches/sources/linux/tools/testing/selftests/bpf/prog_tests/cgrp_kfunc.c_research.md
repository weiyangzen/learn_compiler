# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgrp_kfunc.c

## Purpose
Validates cgroup kfunc acquire/release, lookup, ancestor, ID, and namespace behavior from BPF programs, including expected verifier failures.

## Important APIs/data structures
Uses `cgrp_kfunc_success` and `cgrp_kfunc_failure` skeletons, cgroup helpers, `bpf_program__attach`, `bpf_prog_test_run_opts`, `fork`, `pipe`, `unshare(CLONE_NEWCGROUP)`, and BSS counters `pid`, `err`, and `invocations`.

## Control flow
The main test sets up the cgroup environment, runs each named success program by attaching it, creating/removing a test cgroup, and checking one invocation with no error. The namespace subtest forks a child that joins a cgroup, unshares the cgroup namespace, runs the BPF program directly, and reports status through a pipe. Failure skeleton tests run afterward.

## Dependencies
Requires cgroup kfunc kernel support, cgroup namespaces, generated skeletons, and privileged cgroup operations.

## Integration points
Links BPF kfunc lifetime rules with filesystem cgroup creation/removal and namespace translation.

## Risks
Forked cleanup and namespace-specific cgroup IDs can be brittle on restricted systems.

## Test/build signals
Success is exact invocation count, zero BSS error, successful child result, and expected failure skeleton outcomes.
