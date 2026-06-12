# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_xattr.c

## Purpose
Exercises BPF access to cgroup filesystem extended attributes and cgroup read-xattr behavior.

## Important APIs/data structures
Uses `read_cgroupfs_xattr` and `cgroup_read_xattr` skeletons, `test__join_cgroup`, `set_cgroup_xattr`, `sys_gettid`, and BSS flags `found_value_a` and `found_value_b`. Constants define parent and child cgroup paths plus `user.bpf_test`.

## Control flow
`test_cgroup_xattr` runs the generated `cgroup_read_xattr` skeleton tests and then a manual subtest. The manual path creates parent and child cgroups, sets different xattr values on each, loads and attaches a tracing skeleton targeted to the current tid, opens a temporary file to trigger activity, then verifies both values were found.

## Dependencies
Requires user xattr support on the cgroup filesystem, cgroup helper support, and generated skeletons.

## Integration points
Connects cgroup filesystem metadata with BPF programs observing kernel-side file/cgroup activity.

## Risks
Fails on systems where xattrs are disabled or cgroupfs behavior differs.

## Test/build signals
Success requires generated skeleton tests to pass and both BSS discovery flags to become true.
