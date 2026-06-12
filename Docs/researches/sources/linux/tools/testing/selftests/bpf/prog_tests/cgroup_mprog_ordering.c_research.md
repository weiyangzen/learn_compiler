# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_ordering.c

## Purpose
Tests multi-program cgroup getsockopt execution ordering, particularly relative attach behavior with and without relative file descriptors.

## Important APIs/data structures
Uses `cgroup_preorder.skel.h`, cgroup helper APIs, `bpf_program__attach_cgroup_opts`, `bpf_cgroup_opts`, a test socket, and skeleton BSS fields that record execution order.

## Control flow
The test creates a parent cgroup and socket, attaches getsockopt programs with ordering options, invokes `getsockopt`, and verifies the BPF-observed order. It runs cases for relative attach with and without relative FD information.

## Dependencies
Depends on cgroup getsockopt hook support, generated skeleton, cgroup helpers, socket syscalls, and mprog ordering kernel support.

## Integration points
Complements option-level mprog tests by validating actual runtime hook execution order.

## Risks
The behavioral signal comes from hook execution order, so a failed socket trigger can mask attach behavior. Relative FD semantics are kernel-version sensitive.

## Test/build signals
Pass signals include successful attach, successful socket option trigger, and BSS order/counter values matching expected program order.
