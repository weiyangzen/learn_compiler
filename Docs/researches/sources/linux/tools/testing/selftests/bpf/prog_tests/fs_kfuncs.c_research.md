# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fs_kfuncs.c

## Purpose
Validates filesystem-related BPF kfuncs for xattr lookup, setting/removing security xattrs, and fs-verity digest access.

## Important APIs/Data Structures
Uses `test_get_xattr`, `test_set_remove_xattr`, and `test_fsverity` skeletons; `/tmp/test_progs_fs_kfuncs`; xattr syscalls; `FS_IOC_ENABLE_VERITY`; `FS_IOC_MEASURE_VERITY`; `struct fsverity_enable_arg`; and BSS flags recording kfunc results.

## Control Flow
Subtests create a temporary file, configure xattrs or fs-verity state, load and attach the relevant BPF program for the current PID, trigger filesystem hooks through `getxattr()`, `setxattr()`, or reopening the file, and validate BSS flags plus userspace xattr state.

## Dependencies
Requires filesystem support for xattrs and optionally fs-verity, Linux security hook paths, libbpf skeletons, and sufficient permissions for `security.bpf.*` xattrs where applicable.

## Integration Points
Exercises BPF LSM/filesystem kfuncs against real VFS operations and verifies interactions between BPF-side mutations and userspace xattr visibility.

## Risks
Local `/tmp` filesystem may not support xattrs or fs-verity, leading to skips. Security namespace policies can affect xattr operations. The test removes a fixed temporary path and must avoid stale files.

## Test/Build Signals
Expected signals include successful skeleton load/attach, correct allow/deny xattr observations, bar xattr set/remove transitions, SELinux xattr failure flags, fs-verity digest match, or explicit skips for unsupported filesystems.
