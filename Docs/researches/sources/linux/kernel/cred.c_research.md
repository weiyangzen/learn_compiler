# Research: sources/linux/kernel/cred.c

## Purpose
This file implements task credential lifetime, copying, commitment, comparison, and kernel-service credential preparation. It enforces the copy-modify-commit model used by Linux credentials and coordinates reference counting across users, groups, namespaces, ucounts, keyrings, and LSM security blobs.

## Important APIs and Data Structures
- `cred_jar` is the slab cache for `struct cred`.
- `__put_cred()` and `put_cred_rcu()` release credentials, optionally through RCU.
- `exit_creds()` drops a task's objective and subjective credential references.
- `get_task_cred()` safely pins another task's objective credentials under RCU.
- `cred_alloc_blank()`, `prepare_creds()`, `prepare_exec_creds()`, and `prepare_kernel_cred()` allocate editable credential sets.
- `copy_creds()` handles fork/clone credential sharing or duplication.
- `commit_creds()` atomically installs new credentials on current.
- `abort_creds()`, `cred_fscmp()`, `set_cred_ucounts()`, `set_security_override()`, and `set_create_files_as()` provide supporting operations.

## Control Flow
Most callers allocate or copy credentials with `prepare_creds()`, modify the returned mutable copy, then either `commit_creds()` or `abort_creds()`. `commit_creds()` checks that subjective credentials are not overridden, takes an extra reference for subjective use, updates dumpability and parent-death signal on privilege changes, notifies keyrings of fsuid/fsgid changes, adjusts process ucounts and namespaces, publishes `real_cred` and `cred` with RCU assignment, emits proc connector UID/GID events, and drops both old references.

`copy_creds()` shares credentials for threads when possible, but duplicates them for cases such as thread keyring inheritance, non-thread forks, and new user namespaces. Credential destruction waits for RCU unless `non_rcu` is set, then frees LSM state, keyrings, group info, uid/user namespace, and ucounts.

## Dependencies
The file depends on scheduler task structures, RCU, slab allocation, keyrings, user namespaces, ucounts, group info, capability sets, LSM hooks, binfmt/dumpability, proc connector events, uid/gid helpers, and initial task credentials.

## Integration Points
Fork, exec, exit, set*id, namespace creation, filesystem access checks, kernel work impersonation, and LSM operations all rely on these helpers. Other code must not modify committed credentials directly; it prepares a new set and commits it. Filesystem code can use `cred_fscmp()` for stable ordering by fsuid/fsgid/groups.

## Risks
Credential reference counts are security-critical. Publishing credentials before dumpability changes are visible would create ptrace races, hence the explicit write barrier in `commit_creds()`. Failing to call `abort_creds()` on preparation errors leaks references. Namespace and ucount transitions must keep process counts balanced. `prepare_kernel_cred()` rejects a NULL daemon and derives LSM state from the reference task, so callers must pass a valid base.

## Test and Build Signals
Build coverage varies with `CONFIG_KEYS`, `CONFIG_SECURITY`, `CONFIG_KEYS_REQUEST_CACHE`, and user namespace support. Runtime signals include LTP-style credential, setuid/setgid, exec, keyring, and user-namespace tests; RCU/debug refcount checking; and security-module tests around `security_prepare_creds()`, `security_cred_free()`, and override/create-files-as hooks.
