# Research: sources/linux/security/selinux/hooks.c

## Purpose
`hooks.c` is the primary SELinux LSM object-manager implementation. It owns the global `selinux_state`, early boot enable/enforcing parameters, per-object LSM blob sizing, and the large `selinux_hooks[]` table that binds SELinux decisions to Linux security hooks for credentials, filesystems, inodes, files, tasks, IPC, networking, keys, Infiniband, BPF, perf, and io_uring. It also registers optional Netfilter hooks used for packet-level SELinux checks.

## Important APIs/Data Structures
The file exports `selinux_complete_init()` and, when Netfilter is enabled, `selinux_nf_ip_init()`. Internally it defines `selinux_blob_sizes`, `selinux_lsmid`, `selinux_hooks[]`, mount option parsing via `struct selinux_mnt_opts`, AVC reset callbacks, and numerous hook implementations named `selinux_<subsystem>_<operation>`. Core security data is accessed through helpers from `objsec.h`, especially `cred_security_struct`, `inode_security_struct`, `file_security_struct`, `superblock_security_struct`, `sk_security_struct`, and related blob accessors.

## Control Flow
Boot begins with kernel parameters such as `enforcing=` and `selinux=` setting initial state. `DEFINE_LSM(selinux)` invokes `selinux_init()`, which initializes `selinux_state`, the AVC and supporting caches, the initial task SID, audit configuration, and registers all hooks with `security_add_hooks()`. Runtime hook flow is generally: derive source/target SIDs from LSM blobs or policy lookups, map the kernel operation to SELinux class/permission bits, call `avc_has_perm()` or extended-permission helpers, then update object labels or audit state as needed. Filesystem paths perform superblock option parsing, label behavior selection, xattr/genfs fallback, inode label initialization, and delayed superblock setup once policy becomes available. Network paths parse IPv4/IPv6/SCTP state, combine socket, peer label, secmark, node, port, interface, NetLabel, and XFRM state, and enforce packet/socket permissions. Final registration also installs per-net Netfilter callbacks for forward, local output, and postroute enforcement.

## Dependencies
This file depends on the Linux LSM framework, VFS, credentials, mount API, networking, Netfilter, NetLabel, SCTP, XFRM, audit, keys, BPF, perf events, io_uring, and SELinux security-server interfaces. Local dependencies include `initcalls.h`, `avc.h`, `objsec.h`, `netif.h`, `netnode.h`, `netport.h`, `ibpkey.h`, `xfrm.h`, `netlabel.h`, `audit.h`, and `avc_ss.h`.

## Integration Points
The central integration point is `security_add_hooks(selinux_hooks, ...)`, where each Linux LSM callback is mapped to a SELinux function. `DEFINE_LSM(selinux)` declares the module identity, legacy/exclusive flags, enable pointer, blob sizes, and init functions. AVC reset callbacks flush network caches, Infiniband PKey caches, audit rules, and notify other LSM listeners. Netfilter integration occurs through `register_pernet_subsys()` and the `selinux_nf_ops` hook array. Policy integration is through `security_*` functions that compute SIDs, validate contexts, and perform transition checks.

## Risks
The biggest risks are semantic drift between hook behavior, `secclass_map`, generated permission constants, and policy capabilities. Label initialization is sensitive to RCU, sleeping constraints, inode lifetime, and delayed policy load. Mount option handling can accidentally weaken or overconstrain labeling if duplicate/incompatible option checks regress. Network enforcement spans several optional subsystems, so feature-flag combinations can hide failures. The ordered `selinux_hooks[]` comment is important because clone/allocation hooks can access blobs initialized by earlier hooks.

## Test/Build Signals
Build signals include compiling with varied `CONFIG_SECURITY_SELINUX`, `CONFIG_NETFILTER`, `CONFIG_IPV6`, `CONFIG_NETLABEL`, `CONFIG_SECURITY_NETWORK_XFRM`, `CONFIG_KEYS`, `CONFIG_SECURITY_INFINIBAND`, `CONFIG_BPF_SYSCALL`, `CONFIG_PERF_EVENTS`, and `CONFIG_IO_URING` combinations. Runtime signals include SELinux boot logs, audit AVCs, mount option tests, xattr/genfs labeling tests, policy reload/reset behavior, socket and packet labeling tests, and LSM selftests that exercise process, filesystem, network, key, BPF, perf, and io_uring hooks.
