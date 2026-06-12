# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_preorder.c

## Purpose
Tests cgroup getsockopt program execution order for normal hierarchical order versus preorder-enabled attachment.

## Important APIs/data structures
Uses `cgroup_preorder.skel.h`, cgroup helper APIs, `bpf_program__attach_cgroup_opts`, `bpf_cgroup_opts`, sockets, and skeleton BSS state that captures program call sequence.

## Control flow
The helper attaches programs to parent and child cgroups, invokes `getsockopt`, and validates the observed order. `test_cgroup_preorder()` creates cgroups and a socket, then runs both all-preorder and mixed/non-preorder scenarios.

## Dependencies
Depends on cgroup helpers, generated skeleton, getsockopt cgroup hook support, and socket creation.

## Integration points
Validates the runtime behavior of `BPF_F_PREORDER` in cgroup hook dispatch.

## Risks
Expected order is subtle because hierarchy and attach-time ordering interact. The test can fail if the process is not in the intended child cgroup when the socket hook fires.

## Test/build signals
Pass signals are successful attach and exact BSS-recorded call order for both preorder and non-preorder configurations.
