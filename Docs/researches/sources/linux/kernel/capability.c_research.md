# Research: sources/linux/kernel/capability.c

## Purpose

`capability.c` implements the kernel-facing capability syscall plumbing and common capability query helpers. Under `CONFIG_MULTIUSER`, it validates user capability ABI versions, services `capget` and `capset`, and exposes helpers for checking task, namespace, file-open, inode-mapping, and ptrace-related privileges.

It also owns the `file_caps_enabled` boot-time switch. The `no_file_caps` setup option disables file capabilities by setting that global to zero.

## Important APIs and Data Structures

- `file_caps_enabled` records whether file capabilities are active.
- `cap_validate_magic()` reads the userspace capability header version, selects the number of 32-bit words to copy, warns on legacy/deprecated ABI use, and writes the kernel-supported version back on unknown input.
- `SYSCALL_DEFINE2(capget, ...)` returns effective, permitted, and inheritable capabilities for the current task or another positive pid.
- `SYSCALL_DEFINE2(capset, ...)` accepts userspace capability data and applies capability changes to the current task only.
- `mk_kernel_cap()` combines low/high 32-bit userspace fields into a masked `kernel_cap_t`.
- `has_ns_capability()`, `has_ns_capability_noaudit()`, and `has_capability_noaudit()` test another task's credentials without setting `PF_SUPERPRIV`.
- `ns_capable()`, `ns_capable_noaudit()`, `ns_capable_setid()`, and `capable()` test current credentials and set `PF_SUPERPRIV` on success.
- `file_ns_capable()` checks the credentials captured when a file was opened.
- `privileged_wrt_inode_uidgid()` and `capable_wrt_inode_uidgid()` combine namespace capability with inode uid/gid mapping checks.
- `ptracer_capable()` checks saved ptracer credentials for `CAP_SYS_PTRACE`.

The central data structures are `cap_user_header_t`, `cap_user_data_t`, `struct __user_cap_data_struct`, `kernel_cap_t`, `struct cred`, `struct user_namespace`, `struct file`, `struct inode`, and `struct mnt_idmap`.

## Control Flow

Capability ABI entry begins in `cap_validate_magic()`. It copies `header->version` from userspace, maps v1 to one 32-bit word, maps v2/v3 to the current two-word layout, and returns `-EINVAL` after publishing `_KERNEL_CAPABILITY_VERSION` when the caller supplied an unknown version.

`capget` validates the header, handles the historical `dataptr == NULL` probe case, reads `header->pid`, rejects negative pids, and delegates to `cap_get_target_pid()`. For non-current pids, `cap_get_target_pid()` uses an RCU read-side section plus `find_task_by_vpid()` before calling `security_capget()`. Returned 64-bit capability masks are split into low/high 32-bit fields and copied to userspace.

`capset` validates the header, reads the target pid, rejects attempts to alter any process other than the current task, copies the requested capability words from userspace, converts them to `kernel_cap_t`, prepares new credentials, asks the LSM layer through `security_capset()`, logs through audit, and commits or aborts the new credentials.

The helper path is deliberately thinner: task-based helpers wrap `security_capable()` under RCU when reading another task's credentials; current-task helpers validate the capability number and set `PF_SUPERPRIV` only when the LSM check succeeds; file and ptrace helpers check stored credentials without marking the current task privileged.

## Dependencies

This file depends on the Linux security module hooks in `<linux/security.h>`, audit logging, syscall definitions, pid namespace lookup, user namespace state, userspace copy helpers, and credential lifetime helpers such as `prepare_creds()`, `commit_creds()`, and `abort_creds()`.

The syscall portion is compiled under `CONFIG_MULTIUSER`; the file/inode helpers remain outside that block. Capability width and masks come from `<linux/capability.h>`, including `_LINUX_CAPABILITY_VERSION_*`, `_LINUX_CAPABILITY_U32S_*`, `CAP_VALID_MASK`, and `cap_valid()`.

## Integration Points

`capget` and `capset` are the userspace ABI for process capabilities. They integrate with libcap and legacy applications, including compatibility behavior for older capability versions.

The exported helpers are consumed by kernel subsystems that need privilege decisions: namespace code, filesystem permission paths, file operation handlers, ptrace-sensitive code, and callers that must distinguish audited from unaudited checks. The cgroup v1 mount and release-agent logic in the allowed set uses capability helpers such as `ns_capable()`, `capable()`, and `file_ns_capable()`.

## Risks

- The v1 ABI silently drops upper capability bits on `capget`, which is intentional for legacy fail-safe behavior but can surprise old capget/modify/capset flows.
- `capset` must preserve the rule that only the current process can change its capabilities; relaxing this would reintroduce removed group-process semantics.
- Incorrect userspace copy sizing or version validation would corrupt the capability ABI.
- Current-task capability helpers mark `PF_SUPERPRIV` on success; using those where a passive check is intended can change audit/accounting signals.
- File credential checks must use `file->f_cred`, not current credentials, to avoid inherited file descriptor privilege confusion.

## Test and Build Signals

- Build coverage should include `CONFIG_MULTIUSER=y` so `capget`, `capset`, and exported current-task helpers compile.
- Syscall tests should cover known capability ABI versions, unknown version probing, null dataptr probing, negative pid rejection, non-current pid reads, and non-current pid `capset` denial.
- LSM/audit integration is signaled by successful `security_capget()`, `security_capset()`, `security_capable()`, and `audit_log_capset()` paths.
- Namespace and filesystem permission tests should exercise `file_ns_capable()` and inode uid/gid mapping behavior.
