# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_vfs_accept.c

## Purpose
This file contains positive verifier tests for VFS-related BPF kfuncs in LSM programs. It confirms that trusted task, file, path, and dentry-derived pointers are accepted when passed to VFS kfuncs or dereferenced safely.

## Important APIs/Data Structures
The key kfuncs are `bpf_get_task_exe_file`, `bpf_put_file`, and `bpf_path_d_path`. The file uses `struct task_struct`, `struct file`, `struct path`, `struct inode`, and `struct dentry` from `vmlinux.h`, plus a static `buf[64]` for path output.

## Control Flow
Programs acquire the current task's executable file in sleepable and non-sleepable LSM hooks, release it when non-null, acquire a file from an LSM task argument, stringify path arguments, stringify `file->f_path`, and check `new_dentry->d_inode` for null before reading `i_ino` in inode rename.

## Dependencies
It depends on BTF-enabled LSM program types, `bpf_tracing.h` `BPF_PROG` wrappers, `bpf_experimental.h` kfunc declarations, and verifier trusted-pointer tracking.

## Integration Points
The file is part of verifier acceptance coverage for VFS kfuncs. It integrates with LSM hook attachment names such as `lsm.s/file_open`, `lsm/file_open`, `lsm.s/task_alloc`, `lsm.s/inode_getattr`, and `lsm.s/inode_rename`.

## Risks
Trusted-pointer semantics are subtle: embedded trusted fields such as `file->f_path` must stay accepted, while nullable fields such as `d_inode` require guards. Kernel BTF or kfunc availability changes can affect build or load behavior.

## Test/Build Signals
Expected signal is successful BPF object build and verifier acceptance of every annotated program. Any failure likely indicates a regression in trusted pointer propagation, kfunc allowlists, or reference-release tracking.
