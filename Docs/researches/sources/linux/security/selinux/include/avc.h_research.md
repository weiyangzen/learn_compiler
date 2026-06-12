# Research: sources/linux/security/selinux/include/avc.h

## Purpose
`avc.h` exposes the SELinux Access Vector Cache interface to object managers. It provides permission checking, auditing, callback registration, policy sequence tracking, extended-permission checks, and cache statistics controls.

## Important APIs/Data Structures
Important structures are forward-declared `struct avc_entry`, `struct avc_cache_stats`, and `struct selinux_audit_data`. Public APIs include `avc_init()`, `avc_has_perm_noaudit()`, `avc_has_perm()`, `avc_has_extended_perms()`, `avc_policy_seqno()`, `avc_add_callback()`, `avc_get_hash_stats()`, `avc_get_cache_threshold()`, and `avc_set_cache_threshold()`. Inline helpers include `avc_audit_required()` and `avc_audit()`.

## Control Flow
Callers check access by passing source SID, target SID, target class, requested permission bits, and optional audit data. `avc_has_perm_noaudit()` computes and returns a decision without emitting the audit record. `avc_audit()` then determines whether auditing is required and calls `slow_avc_audit()` only for non-fast-path cases. Extended permission checks support ioctl and netlink message subpermissions. Callback masks notify registered consumers of grants, revocations, audit flag changes, resets, and extended permission additions.

## Dependencies
The header depends on Linux audit, LSM audit, spinlock, errno, and address types plus local SELinux generated and policy headers: `flask.h`, `av_permissions.h`, and `security.h`.

## Integration Points
`hooks.c` calls AVC APIs for almost every SELinux enforcement decision and registers reset callbacks for network caches, Infiniband cache, LSM notifications, and audit rules. `objsec.h` uses `avc_policy_seqno()` to validate task-local permission-noaudit cache state.

## Risks
Audit behavior is subtle, especially `auditdeny` and `AVD_FLAGS_NEVERAUDIT`; changes can cause over-auditing, under-auditing, or incorrect dontaudit behavior. Callers that separate no-audit decisions from audit emission must preserve the same decision data. Extended-permission driver/base/permission values must match policy encoding.

## Test/Build Signals
Signals include SELinux permission tests, AVC cache statistics in selinuxfs, policy reload sequence increments, audit allow/deny behavior, extended ioctl/netlink permission checks, and optional per-CPU stats when `CONFIG_SECURITY_SELINUX_AVC_STATS` is enabled.
