# Research: sources/linux/security/lsm_syscalls.c

## Purpose
This file implements the generic Linux Security Module syscalls for getting and setting the current task's LSM attributes and listing active LSM modules.

## Important APIs/Data Structures
- `lsm_name_to_attr()` maps textual attribute names to `LSM_ATTR_*` IDs.
- `SYSCALL_DEFINE4(lsm_set_self_attr)` wraps `security_setselfattr()`.
- `SYSCALL_DEFINE4(lsm_get_self_attr)` wraps `security_getselfattr()`.
- `SYSCALL_DEFINE3(lsm_list_modules)` copies active LSM IDs from `lsm_idlist[]`.

## Control Flow
Setting a self attribute takes `current->signal->cred_guard_mutex`, delegates to the security hook, and releases the mutex. Getting an attribute delegates directly to the security hook. Listing modules validates flags, reads the user-provided output buffer size, writes back the required size, returns `-E2BIG` if insufficient, and otherwise copies each active LSM ID to user memory.

## Dependencies
The file depends on syscall definitions, user-copy helpers, generic security hook APIs, UAPI LSM definitions, and internal `lsm_active_cnt`/`lsm_idlist[]` declarations from `lsm.h`.

## Integration Points
The syscalls expose LSM framework state to userspace. Individual LSMs supply behavior through `security_getselfattr()` and `security_setselfattr()` hook paths.

## Risks
User pointer handling must update size consistently before copying IDs. Attribute setting must remain serialized with credential changes to avoid races with exec or other credential transitions.

## Test/Build Signals
Tests should cover unknown names, valid attribute IDs, set/get delegation errors, `lsm_list_modules()` with zero flags, nonzero flags, undersized buffers, bad pointers, and correct active-module counts.
