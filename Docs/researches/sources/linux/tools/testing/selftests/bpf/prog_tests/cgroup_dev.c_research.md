# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cgroup_dev.c

## Purpose
Tests BPF device cgroup enforcement for `mknod`, read, and write permissions.

## Important APIs/data structures
Uses `dev_cgroup.skel.h`, cgroup helper APIs, `mknod`, `makedev`, file read/write syscalls, and a fixed test cgroup path plus buffer size.

## Control flow
The test joins a device cgroup, loads and attaches the skeleton's device program, creates device nodes with expected allow/deny outcomes, and checks read/write operations against device files using expected errno behavior.

## Dependencies
Depends on device cgroup BPF support, permission to create device nodes, cgroup helpers, and the `dev_cgroup` skeleton.

## Integration points
Connects BPF cgroup device hook decisions to user-space file operations on character/block device nodes.

## Risks
Requires privileges for `mknod` and device access. Existing files or filesystem restrictions can affect results.

## Test/build signals
Pass signals are matching success/failure for `mknod`, `read`, and `write` checks, plus successful skeleton load and cgroup attach.
