# Research: sources/linux/tools/testing/selftests/bpf/cgroup_helpers.c

## Purpose
Implements cgroup v2 and net_cls cgroup setup, join, file-write, xattr, removal, and cleanup helpers for selftests.

## Important APIs/data structures
Provides environment functions such as `setup_cgroup_environment`, `cleanup_cgroup_environment`, `create_and_get_cgroup`, `join_cgroup`, `join_root_cgroup`, `write_cgroup_file`, `enable_controllers`, classid helpers, and cgroup id lookup helpers. Uses fixed paths under `/sys/fs/cgroup`, `/mnt`, and `/cgroup-test-work-dir`.

## Control flow
Setup mounts or prepares a work cgroup, enables controllers, and registers cleanup. Join helpers write the current pid to `cgroup.procs`, sometimes from top cgroup downward. Removal uses `nftw` traversal. Classid setup mounts/uses net_cls and writes class ids.

## Dependencies
Uses mount, mkdir/rmdir, file IO, xattr, nftw, sched/clone related headers, `bpf_util.h`, and `cgroup_helpers.h`.

## Integration points
Used by BPF tests and benchmarks that need isolated cgroups for attachment, accounting, or cgroup-local state.

## Risks
Requires privileges and writable cgroup filesystems. Global fixed paths can conflict with concurrent tests. Cleanup is important to avoid leaked cgroups or mounts.

## Test/build signals
Success is nonnegative fds/ids from setup helpers and clean teardown; failures log errno with file/line context.
