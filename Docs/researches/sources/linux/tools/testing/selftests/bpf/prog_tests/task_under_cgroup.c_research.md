# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_under_cgroup.c

## Purpose
This file tests task-under-cgroup detection from BPF across local and remote task contexts. It uses an LSM program and a TP-BTF program to verify that a forked task under a target cgroup is distinguished from the local PID.

## Important APIs/data structures
The generated `test_task_under_cgroup` skeleton exposes rodata `local_pid` and `cgid` plus BSS `remote_pid`. The harness uses `test__join_cgroup`, `get_cgroup_id`, `bpf_program__attach_lsm`, `bpf_program__attach_trace`, `fork`, and `wait`.

## Control flow
The test joins `/foo`, opens the skeleton, seeds current PID in rodata and BSS, writes the cgroup ID to rodata, loads the skeleton, attaches the LSM program first, then attaches the TP-BTF program, forks a child to trigger task activity, detaches the skeleton, and asserts that `remote_pid` no longer equals `local_pid`.

## Dependencies
Dependencies include cgroup helper support, LSM BPF attach support, TP-BTF tracing support, generated skeletons, and fork/wait process lifecycle.

## Integration points
The file integrates cgroup membership helpers with BPF task inspection in both LSM and tracepoint contexts. The attach order is part of the test because attaching the TP-BTF program triggers the LSM program.

## Risks
The test depends on cgroup creation/join behavior and available BPF LSM support. Fork failure or attach-order changes can prevent `remote_pid` from being updated. It assumes the target cgroup ID remains valid during the test.

## Test/build signals
Passing signals are successful cgroup join and ID resolution, successful skeleton load and LSM/TP-BTF attaches, successful fork/wait, and `remote_pid != local_pid`.
