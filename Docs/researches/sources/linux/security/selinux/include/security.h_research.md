# Research: sources/linux/security/selinux/include/security.h

## Purpose

This header is the central public interface for the SELinux security server inside the kernel. It defines the policy version range, SID/class sentinel values, superblock labeling flags, global SELinux state layout, access decision structures, extended permission structures, and the exported security-server functions used by hooks, selinuxfs, network labeling, AVC, and policy loading code.

## Important APIs/Data Structures

- `struct selinux_state` owns global runtime state: enforcement mode when development mode is enabled, initialization flag, policy capability bits, status page/lock, and the RCU-protected active policy with `policy_mutex`.
- `struct selinux_load_state` carries a prepared policy and conversion data between `security_load_policy()` and commit/cancel.
- `struct av_decision`, `struct extended_perms`, and `struct extended_perms_decision` are the primary outputs of access-vector computation.
- Policy version macros from `POLICYDB_VERSION_BASE` through `POLICYDB_VERSION_NEVERAUDIT` define what binary policies this tree can parse.
- Filesystem labeling macros such as `SECURITY_FS_USE_XATTR`, `SECURITY_FS_USE_GENFS`, and mount flags like `CONTEXT_MNT` describe policy decisions for superblocks.
- The header exports security-server calls for AV computation, SID/context translation, type transitions, MLS copy, netif/node/port lookup, genfs lookup, NetLabel conversion, class/permission enumeration, and selinuxfs status notifications.

## Control Flow

Most code includes this header to enter the security server through narrow functions rather than touching policy internals. Fast inline helpers read global state with `READ_ONCE()` or acquire/release semantics, such as `selinux_initialized()`, `selinux_mark_initialized()`, `enforcing_enabled()`, and policy capability accessors. Runtime callers compute decisions with `security_compute_av()` or translate labels with `security_context_to_sid()` and `security_sid_to_context()`. Policy loading follows `security_load_policy()`, then either `selinux_policy_commit()` or `selinux_policy_cancel()`.

## Dependencies

The header depends on core kernel types, RCU/refcount/mutex-facing declarations, `flask.h` for class and initial SID constants, and `policycap.h` for policy capability indices. NetLabel conversion APIs are conditional on `CONFIG_NETLABEL`. Enforcement mutability is conditional on `CONFIG_SECURITY_SELINUX_DEVELOP`.

## Integration Points

This is consumed by SELinux hook implementations, selinuxfs, networking caches, NetLabel/XFRM support, AVC code, and security-server policy internals. The status-page declarations are used by `selinuxfs.c` and netlink notification code to expose policy/enforcement changes to userspace.

## Risks

Incorrect policy version bounds can make valid policies unloadable or allow unsupported policy constructs. Misuse of the global `selinux_state.policy` pointer without RCU/mutex discipline would race policy reload. The extended permission bit helpers assume 256-bit arrays of eight `u32` words; callers must bound indexes correctly. Stubbed NetLabel helpers return negative errors when NetLabel is off, so callers must treat those paths as feature absence rather than ordinary policy denial.

## Test/Build Signals

Build signals include successful compilation under combinations of `CONFIG_NETLABEL`, `CONFIG_SECURITY_SELINUX_DEVELOP`, and policy capability definitions. Runtime signals include selinuxfs `policyvers`, `enforce`, `status`, class/permission enumeration, successful policy load/read, and AVC decisions matching expected policy behavior.
