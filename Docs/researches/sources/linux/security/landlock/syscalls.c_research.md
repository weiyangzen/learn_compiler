# Research: sources/linux/security/landlock/syscalls.c

## Purpose
This file implements the Landlock user-facing syscalls: `landlock_create_ruleset`, `landlock_add_rule`, and `landlock_restrict_self`. It is the boundary between UAPI structures from `<uapi/linux/landlock.h>` and the in-kernel Landlock ruleset/domain machinery.

## Important APIs/Data Structures
- `copy_min_struct_from_user()` wraps `copy_struct_from_user()` with minimum-size and maximum-page-size checks for forward-compatible UAPI structs.
- `build_check_abi()` uses `BUILD_BUG_ON()` to enforce fixed layout and size for `landlock_ruleset_attr`, `landlock_path_beneath_attr`, and `landlock_net_port_attr`.
- `ruleset_fops` defines anonymous ruleset FD behavior; `.read` and `.write` are dummy handlers so the FD can carry read/write modes.
- `landlock_abi_version` is exported here as ABI version `9`.

## Control Flow
`landlock_create_ruleset()` checks initialization, handles version/errata query flags, copies and validates handled filesystem/network/scope masks, creates a ruleset, and returns an anonymous FD. `landlock_add_rule()` fetches a writable ruleset FD and dispatches to path-beneath or network-port rule import helpers. `landlock_restrict_self()` checks `no_new_privs` or `CAP_SYS_ADMIN`, validates restriction flags, prepares new credentials, merges the ruleset into the current domain, optionally invokes thread synchronization, and commits credentials.

## Dependencies
The file depends on Landlock headers for credential, domain, filesystem, network, ruleset, setup, limits, and TSYNC operations. It also relies on core kernel FD, credential, namespace capability, user-copy, and anonymous-inode helpers.

## Integration Points
This is invoked through syscall table entries and emits anonymous ruleset FDs consumed by later Landlock syscalls. It integrates with `tsync.c` through `landlock_restrict_sibling_threads()` and with audit-only fields under `CONFIG_AUDIT`.

## Risks
ABI compatibility is sensitive to struct size/layout changes. FD type/mode checks are critical because ruleset FDs are capability-like objects. TSYNC and credential failure paths must abort prepared credentials exactly once.

## Test/Build Signals
Build-time ABI assertions are embedded in `build_check_abi()`. Runtime coverage should include version/errata queries, invalid masks, invalid FDs, empty rules, network port bounds, `no_new_privs`/capability gating, and `LANDLOCK_RESTRICT_SELF_TSYNC`.
