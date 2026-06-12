# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_vfs_reject.c

## Purpose
This file contains negative verifier tests for VFS-related kfunc misuse. It complements the accept file by proving that null, untrusted, unreleased, wrong-type, wrong-context, and wrong-size arguments are rejected.

## Important APIs/Data Structures
The tested kfuncs are `bpf_get_task_exe_file`, `bpf_put_file`, and `bpf_path_d_path`. It uses `struct task_struct`, `struct file`, `struct path`, `struct inode`, `struct dentry`, and a static `buf[PATH_MAX]`.

## Control Flow
Each program intentionally violates one verifier rule: passing null to trusted args, casting frame storage to a task pointer, walking from trusted pointers into untrusted members, leaking an acquired file reference, releasing an unacquired file, passing wrong struct types, lying about buffer size, calling path kfuncs from non-LSM `fentry`, and dereferencing nullable `new_dentry->d_inode` without a null check.

## Dependencies
It depends on BTF type information, LSM and fentry program loading, `bpf_experimental.h`, `bpf_tracing.h`, and exact verifier diagnostics for trusted and referenced pointer rules.

## Integration Points
The selftest runner loads these programs expecting verifier failure. It validates kfunc contracts for the same VFS helpers used by positive tests.

## Risks
Because the test asserts specific error fragments, legitimate verifier diagnostic refactoring can break it. The invalid buffer-size test also depends on map/global data sizing and `__sz` enforcement.

## Test/Build Signals
Build should succeed, while every BPF load should fail with its annotated message. A load success would indicate a potential trusted-pointer, refcount, or kfunc allowlist regression.
