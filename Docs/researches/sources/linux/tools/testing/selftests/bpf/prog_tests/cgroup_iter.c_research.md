# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_iter.c

## Purpose
Tests cgroup BPF iterator traversal modes, invalid iterator attachment specs, dead cgroup handling, and css-task integration.

## Important APIs/data structures
Uses `cgroup_iter.skel.h`, `iters_css_task.skel.h`, `bpf_program__attach_iter`, `bpf_iter_create`, `union bpf_iter_link_info`, cgroup file descriptors/IDs, and traversal orders such as `BPF_CGROUP_ITER_DESCENDANTS_PRE`, `POST`, `ANCESTORS_UP`, `SELF_ONLY`, and `CHILDREN`.

## Control flow
The test sets up root, parent, and two child cgroups, loads the iterator skeleton, and runs subtests for invalid cgroup FD, invalid simultaneous FD/ID spec, preorder/postorder/ancestor/self/children walks, early termination, dead self-only iteration, and css-task self-only iteration. Iterator output is read from an iterator FD and compared to expected strings.

## Dependencies
Depends on cgroup helper setup, BPF iterator support, generated skeletons, RCU synchronization helpers for dead cgroup testing, and the current process being able to join test cgroups.

## Integration points
Connects kernel cgroup iterator traversal semantics to user-space read output and to BPF program state in skeleton BSS.

## Risks
Expected output strings depend on exact traversal order and cgroup IDs. Dead cgroup testing is timing-sensitive and relies on RCU grace periods.

## Test/build signals
Pass signals are exact iterator output, expected attach failures for invalid specs, successful second read after EOF, and `css_task_cnt == 1` for the css-task case.
