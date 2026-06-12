# Research: sources/linux/fs/quota/kqid.c

## Purpose
`kqid.c` implements small, exported helpers for comparing, ordering, validating, and converting kernel quota identifiers. A `struct kqid` can represent a user, group, or project quota id, and this file centralizes type-aware dispatch to uid/gid/projid primitives.

## Important APIs/data structures
The exported APIs are `qid_eq`, `qid_lt`, `from_kqid`, `from_kqid_munged`, and `qid_valid`. They operate on `struct kqid`, whose `type` selects `USRQUOTA`, `GRPQUOTA`, or `PRJQUOTA`, and then uses the appropriate `kuid_t`, `kgid_t`, or `kprojid_t` member.

## Control flow
Each helper first switches on the quota type. Equality and ordering compare types before comparing typed identifiers. Conversion maps a kernel id into a target `struct user_namespace`; `from_kqid` can return `(qid_t)-1` for unmapped ids, while `from_kqid_munged` returns the namespace overflow id. Invalid or unknown quota types trigger `BUG()`.

## Dependencies
The file depends on `linux/quota.h` identifier definitions, `linux/fs.h` for VFS-visible types, and namespace-aware uid/gid/projid helpers such as `uid_eq`, `gid_lt`, `from_kuid`, and `from_kprojid_munged`.

## Integration points
Quota lookup, tree traversal, syscall marshalling, warning messages, and dquot hashing all use these helpers to avoid open-coding user/group/project differences. `dquot.c`, `quota_tree.c`, `quota.c`, and `netlink.c` rely on `qid_eq` and conversion helpers when crossing between kernel ids, on-disk ids, and user-visible ids.

## Risks
The functions assume that `type` is a valid quota type. A bad type is fatal, so callers must validate user-provided types before creating or comparing `kqid`s. Namespace mapping failures are also significant: callers that need strict behavior must use `from_kqid` or `qid_has_mapping`; user-notification paths usually prefer munged ids.

## Test/build signals
Build signals are exported symbol references from quota code. Runtime coverage comes from user, group, and project quota tests across user namespaces, especially cases where ids are unmapped in a target namespace and should be rejected or reported as overflow.
