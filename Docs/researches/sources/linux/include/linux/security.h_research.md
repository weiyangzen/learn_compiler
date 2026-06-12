# Research: sources/linux/include/linux/security.h

## Purpose
This header is the main public interface for Linux Security Module hooks and common capability helpers. It declares security object types, lockdown reasons, context structures, capability operations, and a broad set of `security_*` hook entry points or inline no-op fallbacks.

## Important APIs/Data Structures
Important structures include `struct lsm_context`, `struct lsm_prop`, and `struct dm_verity_digest`. Enums include `enum lsm_event`, `enum lsm_integrity_type`, and `enum lockdown_reason`. Capability helpers include `cap_capable()`, `cap_capget()`, `cap_capset()`, `cap_bprm_creds_from_file()`, `cap_inode_killpriv()`, and `cap_vm_enough_memory()`. The declared hook families cover credentials, tasks, files, inodes, superblocks, IPC, networking, SCTP, XFRM, paths, keys, audit rules, securityfs, BPF, perf events, io_uring, and initramfs notification.

## Control Flow
Callers invoke `security_*` wrappers at security-relevant decision points. With security support enabled, those wrappers call registered LSM hooks and return allow/deny or fill security metadata. With relevant configs disabled, inline fallbacks typically return success, `-EOPNOTSUPP`, `-EINVAL`, or perform no action depending on the hook. Lockdown callers pass an `enum lockdown_reason` to policy code.

## Dependencies
The header pulls in core kernel, filesystem, capability, memory, key, BPF, socket pointer, and LSM-specific property headers. Large sections are gated by configuration options such as security, network security, XFRM, keys, audit, securityfs, BPF syscall support, perf events, and io_uring.

## Integration Points
This is a cross-subsystem integration point for SELinux, Smack, AppArmor, BPF LSM, common capabilities, VFS, process management, networking, keyrings, audit, securityfs, BPF, perf, io_uring, and kernel lockdown.

## Risks
The surface area is large and security-critical. Callers must preserve hook placement, return-code semantics, and object lifetime rules. Adding lockdown reasons requires keeping `lockdown_reasons` in sync. Fallback behavior differs by hook, so treating all disabled-security paths as identical can create subtle policy or error handling bugs.

## Test/Build Signals
Build signals include coverage with different LSM and subsystem configs, especially disabled-feature fallbacks. Runtime signals include LSM selftests, capability tests, VFS permission tests, network labeling tests, BPF token and program-load checks, lockdown behavior, and securityfs object creation/removal.
