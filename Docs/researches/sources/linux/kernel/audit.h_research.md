# Research: sources/linux/kernel/audit.h

## Purpose

`audit.h` defines private audit subsystem types, constants, prototypes, and configuration-dependent stubs shared by `audit.c`, syscall auditing, filters, watches, fsnotify marks, and tree auditing.

## Important APIs and Data Structures

- `enum audit_state` describes per-task audit context state: disabled, build-on-demand, and always-record.
- `struct audit_entry` wraps a list/RCU node around `struct audit_krule`.
- `struct audit_names` stores pathname/inode/credential/LSM/file-cap data collected during syscall path resolution.
- `struct audit_context` is the per-task syscall/io_uring audit state, including syscall args, return code, stamps, names, credentials, target task data, tree refs, auxiliary data, and type-specific unions.
- `struct audit_cap_data`, `struct audit_proctitle`, `struct audit_stamp`, and `struct audit_netlink_list` support record construction and netlink list replies.
- Prototypes cover filtering, netlink reply creation, panic behavior, rule lifecycle, watch/mark/tree operations, tty handling, LSM/path logging, and syscall audit integration.

## Control Flow

This header shapes cross-file control flow by exposing common helper contracts. Rule parsing and mutation code calls watch/mark/tree functions when it encounters path-based fields. Runtime filtering calls comparator APIs and inode/tree helpers. Audit record generation uses stamp/session/path/tty helpers. When `CONFIG_AUDITSYSCALL` is disabled, stubs turn syscall-specific watch/tree operations into no-ops, errors, or bug traps according to whether the call should be reachable.

## Dependencies

The header depends on fs types, audit UAPI definitions, security/LSM types, skbs, mqueue UAPI, tty types, and `open_how`. Conditional sections depend on `CONFIG_AUDITSYSCALL`.

## Integration Points

`audit.c`, `auditfilter.c`, `audit_watch.c`, `audit_fsnotify.c`, and `audit_tree.c` all include this header. Syscall auditing code uses `audit_context` and `audit_names` to connect path/syscall collection with final record emission. LSM and filesystem code integrate through declared callbacks and helpers.

## Risks

`audit_context` is a large shared structure with fields used by multiple subsystems; layout or semantic changes can affect syscall auditing, io_uring auditing, IPC auditing, and path logging. Stub behavior under `!CONFIG_AUDITSYSCALL` must match unreachable call assumptions. Watch/tree prototypes use opaque types, so ownership and locking rules are enforced by implementation rather than by the type system.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_AUDITSYSCALL`, plus all users of private audit APIs resolving correctly. Runtime signals include syscall audit contexts collecting names, filters matching inode/tree/exe fields, and no calls into BUG stubs when syscall auditing is disabled.
