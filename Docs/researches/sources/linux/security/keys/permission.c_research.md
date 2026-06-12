# Research: sources/linux/security/keys/permission.c

## Purpose

This file centralizes key permission checks and validity checks. It maps a requested operation to the correct permission bit set, combines owner/group/other permissions with possessor permissions, asks the LSM for final authorization, and reports whether a key is invalidated, revoked/dead, or expired.

## Important APIs/Data Structures

- `key_task_permission()` checks a `key_ref_t` against supplied credentials and an `enum key_need_perm`.
- `key_validate()` checks key flags and expiry for operational validity.
- Permission masks include view, read, write, search, link, and setattr classes for other/user/group/possessor scopes.
- Special permission requests such as `KEY_NEED_UNLINK`, `KEY_SYSADMIN_OVERRIDE`, `KEY_AUTHTOKEN_OVERRIDE`, and `KEY_DEFER_PERM_CHECK` skip bitmask checks and go directly to LSM handling.

## Control Flow

For ordinary permissions, `key_task_permission()` selects the other-permission mask for the requested need, then chooses the applicable permission byte: owner if the key UID matches credential fsuid, group if the gid matches fsgid or supplementary groups, otherwise other. If the key reference is possessed, possessor permissions are ORed in. The function rejects missing bits with `-EACCES`; otherwise it calls `security_key_permission()`.

`key_validate()` reads flags and expiry, returns `-ENOKEY` for invalidated keys, `-EKEYREVOKED` for revoked or dead keys, `-EKEYEXPIRED` for expired keys, or 0 for usable keys.

## Dependencies

The file depends on credential identity helpers, group membership search, key reference possession tagging, LSM key permission hooks, key flags, and current real-time seconds.

## Integration Points

Most files in this work item use `key_permission()` or `key_task_permission()` before operations. `lookup_user_key()` combines validation and permission checking. `keyring_search_rcu()` uses it during traversal. `keyctl.c` relies on it to enforce user-visible operation rules. `proc.c` uses it to hide keys the reader cannot view.

## Risks

Permission semantics are subtle because possessor permissions are additive and can be gained by finding a key through process keyrings. Special override requests rely entirely on later LSM or caller-specific checks, so they must be used only by narrow code paths. `key_validate()` uses real-time expiry and flag snapshots; callers must still hold references/RCU protection appropriate for the key object lifetime.

## Test/Build Signals

Tests should cover owner, group, other, and possessor permission combinations; denied LSM hooks; expired, revoked, invalidated, and dead key returns; and special operations such as unlink and auth-token override. Proc visibility and keyctl read/search behavior provide useful end-to-end signals.
