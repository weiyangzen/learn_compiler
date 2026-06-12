# Research: sources/linux/include/linux/cred.h

## Purpose
This header defines Linux task credentials and supplementary group management. It provides copy-on-write credential structures, reference helpers, scoped override helpers, and macros for current/task identity access.

## Important APIs/data structures
`struct group_info` stores supplementary groups with a refcount and flexible gid array. `struct cred` stores UIDs, GIDs, securebits, capabilities, keyrings, LSM security pointer, user namespace, ucounts, groups, and RCU deletion state. APIs include group allocation/search/sort, `prepare_creds()`, `commit_creds()`, `abort_creds()`, `prepare_kernel_cred()`, `override_creds()`, `revert_creds()`, refcount helpers, and identity accessor macros.

## Control flow
Credential changes follow copy-on-write: prepare a mutable credential, modify it, then commit or abort. Committed credentials are treated as immutable and refcounted. Temporary subjective overrides replace `current->cred` and later revert to the saved pointer. Task credential reads use RCU-safe access patterns.

## Dependencies
It depends on capability, init, key, atomic, refcount, uid/gid, scheduler, and user accounting headers. Optional fields depend on `CONFIG_KEYS`, `CONFIG_SECURITY`, `CONFIG_MULTIUSER`, and `CONFIG_USER_NS`.

## Integration points
This header integrates process identity, VFS permission checks, capabilities, keyrings, LSMs, user namespaces, ucounts, exec/fork/exit paths, and syscall credential changes.

## Risks
Credential lifetime and const-correctness are security-critical. Direct mutation of committed credentials is invalid; callers must use prepare/commit. RCU rules apply when accessing another task's credentials. Ambient capabilities must remain a subset of permitted and inheritable caps.

## Test/build signals
Coverage comes from multiuser, keys, LSM, and user namespace builds. Runtime signals include UID/GID transitions, setgroups behavior, capability invariant checks, credential override scopes, and refcount/RCU debugging.
