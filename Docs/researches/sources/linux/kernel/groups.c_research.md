# Research: sources/linux/kernel/groups.c

## Purpose
Implements supplementary group list allocation, sorting, lookup, credential installation, and the `getgroups`/`setgroups` system calls.

## Important APIs/data structures
Uses `struct group_info` with a flexible `gid` array and refcounted lifetime. Exported helpers include `groups_alloc()`, `groups_free()`, `groups_sort()`, `groups_search()`, `set_groups()`, `set_current_groups()`, `in_group_p()`, and `in_egroup_p()`. Syscalls are `SYSCALL_DEFINE2(getgroups, ...)` and `SYSCALL_DEFINE2(setgroups, ...)`.

## Control flow
Allocation creates a flexible group array and initializes usage and count. `setgroups` checks namespace permission through `may_setgroups()`, validates size, copies user gids into kernel `kgid_t` values, sorts them, installs them into prepared credentials through `set_current_groups()`, and drops its reference. `getgroups` reads current credentials and copies munged gids back to userspace when a buffer is provided.

## Dependencies
Depends on credential copy-on-write APIs, user namespace gid translation, LSM hook `security_task_fix_setgroups()`, user access helpers, sorting, and capability checks (`CAP_SETGID` plus user namespace setgroups policy).

## Integration points
Filesystem and permission checks use `in_group_p()`/`in_egroup_p()`. Credential update logic integrates with `prepare_creds()`, `commit_creds()`, and LSM validation.

## Risks
`groups_search()` assumes the group array is sorted; callers installing unsorted groups would cause false negatives. User namespace translation can fail for invalid gids. `set_current_groups()` must abort credentials on LSM failure to avoid leaks or partial state.

## Test/build signals
Build is unconditional kernel credential support. Runtime signals include syscall error handling for negative sizes, too-small `getgroups` buffers, invalid gids, permission failures, sorted membership checks, and LSM-denied group changes.
