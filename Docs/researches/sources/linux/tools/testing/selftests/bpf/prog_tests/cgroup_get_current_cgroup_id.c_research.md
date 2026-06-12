# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_get_current_cgroup_id.c

## Purpose
Tests `bpf_get_current_cgroup_id` through a cgroup-attached BPF program.

## Important APIs/data structures
Uses `get_cgroup_id_kern.skel.h`, cgroup helper APIs, `get_cgroup_id`, skeleton BSS or map state, and a fixed test cgroup path.

## Control flow
The test creates and joins the test cgroup, loads and attaches the skeleton, sets the expected PID in BSS, triggers the attached program with a `nanosleep` syscall, and compares the BPF-observed cgroup ID with the user-space ID from helpers.

## Dependencies
Depends on cgroup helper setup, generated skeleton, and kernel support for the current-cgroup-ID helper in the target hook.

## Integration points
Verifies consistency between user-space cgroup ID discovery and BPF helper-returned IDs.

## Risks
Any mismatch in joined cgroup versus attached tracing/syscall context can produce false failures. The BPF side filters by expected PID, so setting BSS before `nanosleep` is required.

## Test/build signals
Pass signals are successful cgroup creation, skeleton load/attach, successful `nanosleep`, and equality between expected and observed cgroup IDs.
