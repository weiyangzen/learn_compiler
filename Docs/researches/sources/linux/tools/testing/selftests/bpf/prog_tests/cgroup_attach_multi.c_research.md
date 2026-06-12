# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_attach_multi.c

## Purpose
Tests cgroup skb multi-attach, override inheritance, effective program queries, detach, and replace behavior across a nested cgroup hierarchy.

## Important APIs/data structures
Uses hand-built cgroup skb programs, an array map counter, cgroup storage maps, `bpf_prog_attach`, `bpf_prog_attach_opts`, `bpf_prog_detach2`, `bpf_prog_query`, and `bpf_map_lookup/update_elem`.

## Control flow
The test creates five nested cgroups, joins the deepest, attaches programs with multi, override, and exclusive flags at different levels, runs ping to verify the sum of executed program values, queries effective program IDs, tests ENOSPC query behavior, detaches programs, and exercises replace error and success paths.

## Dependencies
Depends on cgroup helpers, `ping`, map creation, cgroup storage support, and raw BPF instruction loading.

## Integration points
Targets kernel cgroup attach semantics and effective program calculation over inherited cgroup chains.

## Risks
Expected counter sums encode attach ordering and inheritance semantics. Query buffer behavior and replacement errno values are kernel-contract sensitive.

## Test/build signals
Signals are exact map counter sums after traffic, correct effective program counts and IDs, expected `ENOSPC`, `EINVAL`, `EBADF`, and `ENOENT` failures, and successful detach/replace operations.
