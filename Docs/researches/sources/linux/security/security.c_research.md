# Research: sources/linux/security/security.c

## Purpose

`security.c` is the core Linux Security Module (LSM) dispatch layer. It exposes the `security_*` entry points used by kernel subsystems and fans each request out to the active LSM hooks registered in the static-call table. The file also owns common LSM blob allocation for kernel objects such as credentials, inodes, files, superblocks, IPC objects, sockets, keys, BPF objects, block devices, and tasks.

The file is intentionally broad: binder, ptrace, capability checks, exec, filesystem, inode, file, task, IPC, proc attributes, security contexts, watch queues, network/socket hooks, XFRM, keys, audit rules, BPF, lockdown, perf events, io_uring, and initramfs notification all enter through this wrapper layer.

## Important APIs/data structures

- `lockdown_reasons[]` maps `enum lockdown_reason` values to audit-friendly strings shared by LSMs.
- `lsm_debug`, `lsm_active_cnt`, `lsm_idlist[]`, and `blob_sizes` expose global LSM state after initialization.
- `lsm_file_cache`, `lsm_backing_file_cache`, and `lsm_inode_cache` are slab caches for composite security blobs on performance-sensitive objects.
- `struct lsm_static_calls_table static_calls_table` contains per-hook static-call metadata generated from `<linux/lsm_hook_defs.h>`.
- `call_int_hook()` and `call_void_hook()` are the central dispatch macros. Integer hooks return the first non-default result; void hooks invoke all active implementations.
- `lsm_for_each_hook()` iterates active static calls when a hook needs non-standard aggregation rather than the default `call_int_hook()` behavior.
- Blob helpers include `lsm_blob_alloc()`, `lsm_cred_alloc()`, `lsm_inode_alloc()`, `lsm_task_alloc()`, `lsm_ipc_alloc()`, `lsm_msg_msg_alloc()`, `lsm_bdev_alloc()`, and conditional helpers for keys and BPF.
- User context helpers include `lsm_fill_user_ctx()`, `security_getselfattr()`, and `security_setselfattr()`.

## Control flow

The first major flow is static hook dispatch setup. Macros expand over `<linux/lsm_hook_defs.h>` to define one static call and one static key per hook slot. `static_calls_table` stores the static-call key, trampoline, and active key for each hook. Runtime wrappers use this table to call only active hooks.

The second flow is object allocation and cleanup. For an object with a security blob, the wrapper first allocates the composite blob using the configured size or slab cache, then invokes the corresponding `*_alloc_security` LSM hook. On hook failure, the wrapper calls the paired free routine to release partial state. Examples include `security_sb_alloc()`, `security_inode_alloc()`, `security_file_alloc()`, `security_task_alloc()`, IPC allocation, BPF allocation, and block-device allocation.

Most `security_*` functions are thin wrappers over `call_int_hook()` or `call_void_hook()`. They preserve kernel subsystem semantics while hiding multiple-LSM dispatch. Special cases use custom aggregation:

- `security_vm_enough_memory_mm()` checks all `vm_enough_memory` hooks to decide whether `__vm_enough_memory()` should be called with `cap_sys_admin`.
- `security_fs_context_parse_param()` lets multiple LSMs consume mount parameters and treats `-ENOPARAM` as "not mine".
- `security_inode_init_security()` collects xattrs from all LSMs, calls the filesystem `initxattrs` callback once, and frees allocated xattr values.
- `security_getselfattr()` can gather attributes from all LSMs or a single requested LSM and reports required buffer size through userspace.
- `security_setselfattr()`, `security_getprocattr()`, and `security_setprocattr()` route to the LSM identified by the requested LSM id when present.
- `security_inode_rename()` invokes the rename hook in both directions for `RENAME_EXCHANGE`.

## Dependencies

This file depends on core kernel headers for BPF, capabilities, VFS, credentials, mmap, mount, xattrs, IPC, perf, sockets, and static LSM hook definitions. It includes `"lsm.h"` for internal LSM infrastructure and uses hook metadata from `<linux/lsm_hook_defs.h>`.

Conditional compilation gates some families behind configuration symbols, including `CONFIG_KEYS`, `CONFIG_BPF_SYSCALL`, `CONFIG_SECURITY_PATH`, `CONFIG_WATCH_QUEUE`, and networking-related features represented by the hook declarations and included headers.

The dispatch logic depends on kernel static calls and static branches. It supports `CONFIG_HAVE_STATIC_CALL` by storing trampolines in `static_calls_table`, while still defining a hook dispatch structure when trampolines are unavailable.

## Integration points

Kernel subsystems call the exported `security_*` APIs instead of directly invoking individual LSMs. Several wrappers are exported with `EXPORT_SYMBOL` or `EXPORT_SYMBOL_GPL`, including mount option helpers, dentry/inode labeling helpers, file ioctl/open helpers, security-context conversion helpers, socket hooks, networking/XFRM hooks, key hooks, BPF hooks, block-device hooks, and lockdown.

The file integrates with:

- VFS and path walking through inode, dentry, path, mount, superblock, and xattr hooks.
- Credential and task lifecycle through allocation, prepare, transfer, and free hooks.
- Proc and syscall-facing LSM APIs through `security_getselfattr()`, `security_setselfattr()`, `security_getprocattr()`, and `security_setprocattr()`.
- Networking through socket, SCTP, MPTCP, tunnel, secmark, flow classification, XFRM, and InfiniBand hooks.
- Audit and policy-specific modules through security context translation and audit rule callbacks.
- BPF, perf, lockdown, io_uring, and kernel file/data loading checks.

## Risks

The main risk is dispatch semantics: changing default return handling or early-exit behavior can silently alter how multiple LSMs compose. Hooks that intentionally aggregate results, such as mount parameter parsing or xattr initialization, are especially sensitive.

Blob lifecycle is another high-risk area. Allocation failures must unwind both generic blobs and LSM-owned state. Inode security blobs are freed through RCU, and the comments warn that `security_inode_permission()` can still run after `security_inode_free()`, so LSMs must delay state release until the RCU free hook when needed.

Userspace-copy paths must maintain strict size and overflow checks. `lsm_fill_user_ctx()`, `security_getselfattr()`, and `security_setselfattr()` touch user buffers and rely on aligned lengths, `copy_to_user()`, `copy_from_user()`, `memdup_user()`, and `check_add_overflow()`.

Private inode bypass checks (`IS_PRIVATE`) are scattered across path and inode wrappers. Missing or changing one can expose internal filesystem objects to unnecessary LSM mediation or skip mediation incorrectly.

## Test/build signals

Build coverage comes from compiling the kernel security subsystem with different LSM, networking, BPF, key, path-security, and static-call configurations. Macro expansion over `<linux/lsm_hook_defs.h>` is a strong compile-time signal: hook signature mismatches should fail quickly.

Runtime signals include successful boot with selected LSMs, normal filesystem operations, process attribute syscalls, security xattr creation, socket/network operations, BPF command checks, lockdown decisions, and absence of memory leaks or RCU use-after-free reports under object lifecycle stress.

Useful targeted validation would include exercising multiple stacked LSMs, `security_getselfattr()` buffer sizing including `-E2BIG`, inode xattr initialization with multiple providers, `RENAME_EXCHANGE`, file and inode allocation failure injection, and RCU debugging for inode/file/security blob teardown.
