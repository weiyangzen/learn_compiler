# Research: sources/linux/include/linux/audit.h

## Purpose

`audit.h` is the core in-kernel audit interface. It declares audit rule structures, event constants, logging helpers, syscall-audit hooks, and configuration-dependent no-op fallbacks so kernel code can call audit hooks regardless of whether audit support is enabled.

## Important APIs and Data Structures

Important structures include `struct audit_sig_info`, `struct audit_krule`, `struct audit_field`, `struct audit_ntp_val`, and `struct audit_ntp_data`. `audit_krule` holds rule flags, action, syscall masks, fields, optional architecture and inode quick references, watch/tree/exe state, list links, and priority. `audit_field` stores rule field type, operation, and typed value such as UID, GID, integer, or LSM rule data.

Important APIs include audit logging functions (`audit_log_start()`, `audit_log_format()`, `audit_log_end()`, string/path/context helpers), rule management (`audit_rule_change()`, `audit_list_rules_send()`), login/session helpers, signal and LSM configuration hooks, syscall lifecycle hooks (`audit_alloc()`, `audit_free()`, `audit_syscall_entry()`, `audit_syscall_exit()`), pathname and inode hooks, IPC/socket/MQ/fanotify/timekeeping/netfilter audit hooks, and seccomp or ptrace audit helpers.

## Control Flow

The header is organized around configuration gates. Under `CONFIG_AUDIT`, public logging and rule APIs are extern declarations; without it, they become inline no-ops or safe default return values. `audit_enabled` is an external runtime state when audit is compiled in and a constant `AUDIT_OFF` otherwise.

Under `CONFIG_AUDITSYSCALL`, syscall and object hooks check the current task audit context before dispatching to `__audit_*()` implementations. Fast-path inline wrappers use `unlikely()` and `audit_dummy_context()` to avoid expensive auditing when the current task has no real audit context. Without syscall audit support, the same APIs compile to no-ops and `audit_dummy_context()` returns true.

Special helpers record NTP changes, timekeeping injection offsets, netfilter configuration changes, and fanotify audit responses only when a real context or audit enablement warrants it. `audit_loginuid_set()` uses `audit_get_loginuid()` to test whether a task has a valid login UID.

## Dependencies

The header includes `<linux/sched.h>`, `<linux/ptrace.h>`, `<linux/audit_arch.h>`, `<uapi/linux/audit.h>`, and `<uapi/linux/fanotify.h>`. It references many kernel types through forward declarations, including tasks, paths, files, dentries, inodes, credentials, IPC permissions, LSM identifiers, netlink state, socket buffers, and binary parameters.

It depends on architecture syscall helpers from `<asm/syscall.h>` when `CONFIG_AUDITSYSCALL` is enabled, especially `is_syscall_success()` and `regs_return_value()` for syscall exit processing.

## Integration Points

This header is integrated across syscall entry/exit paths, VFS name and inode tracking, IPC, message queues, seccomp, ptrace, fanotify, kernel module loading, netfilter, timekeeping, and LSM context logging. It also connects user-visible audit rule definitions from UAPI headers to in-kernel rule storage and matching.

The no-op fallbacks are a major integration feature: call sites throughout the kernel can keep audit hooks in place without requiring every build to enable audit or syscall audit.

## Risks

Audit hooks live on hot paths, so branch conditions and dummy-context checks are important for performance. Missing a hook can create an audit visibility gap, while calling a `__audit_*()` implementation without a valid context can waste work or corrupt audit state.

Configuration differences are also risky. Code that assumes real audit state under `CONFIG_AUDIT=n` or `CONFIG_AUDITSYSCALL=n` will instead see default no-op behavior. Several helpers depend on correct task lifetime, path/dentry lifetime, and LSM context lifetime. Rule fields containing LSM data must be updated when LSM rule formats change.

## Test and Build Signals

Build signals include compiling audit-enabled and audit-disabled configurations, plus syscall-audit-enabled and disabled variants. Warnings around missing forward declarations or unavailable syscall helpers indicate integration problems.

Runtime signals include successful audit rule loading/listing, expected syscall records, path and inode records for VFS operations, login UID/session behavior, seccomp audit records, fanotify audit responses, NTP/timekeeping records, and no regression in audit-disabled builds. No build or test was run for this report.
