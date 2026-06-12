# Research: sources/linux/security/smack/smack_lsm.c

## Purpose

`smack_lsm.c` is the main Linux Security Module hook implementation for Smack. It wires Smack labels and rules into VFS, task, credential, IPC, socket, key, audit, notification, overlayfs, and io_uring security decisions. The file owns early Smack LSM registration, blob-size declarations, built-in label initialization, and the late device initcall that brings up smackfs and optional netfilter support.

## Important APIs and Data Structures

- `struct lsm_blob_sizes smack_blob_sizes` declares Smack-specific per-object storage for creds, files, inodes, IPC objects, keys, messages, sockets, superblocks, and xattr slots.
- `struct security_hook_list smack_hooks[]` registers the file's hook functions with the LSM core.
- `struct lsm_id smack_lsmid` identifies Smack as `LSM_ID_SMACK`.
- `struct inode_smack`, `struct task_smack`, `struct socket_smack`, `struct superblock_smack`, `struct smack_known`, and `struct smack_rule` are the main label/rule blobs consumed from `smack.h`.
- Mount-option support uses `struct smack_mnt_opts`, `smack_fs_parameters`, `match_opt_prefix()`, `smack_add_opt()`, and `smack_set_mnt_opts()`.
- Access decisions are funneled through helpers from other Smack units, especially `smk_curacc()`, `smk_tskacc()`, `smk_access()`, `smk_access_entry()`, `smk_import_entry()`, `smk_of_inode()`, `smk_of_current()`, `smk_of_task()`, `smack_privileged()`, and `smack_log()`.
- Network labeling relies on `socket_smack`, `netlbl_*`, CIPSO attributes, `skb->secmark`, host-label lists, and optional IPv6 port-label structures.

## Control Flow

Initialization starts in `DEFINE_LSM(smack)`, which points at `smack_init()`. `smack_init()` creates the `smack_rule_cache`, initializes the initial task's label to floor, registers all hooks with `security_add_hooks()`, marks Smack enabled, initializes built-in labels, and configures audit to use Smack secctx subject/object data. Later, `smack_initcall()` calls `init_smk_fs()` and `smack_nf_ip_init()` after VFS/device setup is far enough along.

Superblock and mount handling initialize default/root/floor/hat labels, parse `smackfs*` mount options, reject unauthorized label-setting mounts, and mark untrusted user-namespace filesystems. Inode flow allocates labels from the current task, initializes creation xattrs, supports transmutation inheritance, fetches labels from Smack xattrs during `d_instantiate`, and enforces read/write/execute/append/lock checks across permission, setattr, ACL, xattr, link, unlink, rmdir, and rename hooks.

Execution flow checks `SMACK64EXEC` through `smack_bprm_creds_for_exec()`. If the file's exec label differs from the current task label, it validates unsafe exec state and ptrace constraints, then changes `bprm->cred`'s task label and may force secureexec behavior.

File hooks store an owner label in `file->f_security`, enforce ioctl, lock, fcntl, mmap, fd receive, open, sigio, and io_uring access rules. Credential hooks initialize, copy, free, and expose `task_smack` state. Task hooks map process-management actions to read, write, or signal-delivery access against the target task label.

Socket and networking flow initializes socket labels, applies NetLabel/CIPSO on IPv4 sockets, checks single-label IPv4/IPv6 hosts, handles optional IPv6 port labeling, validates Unix-domain socket connection/send directions, derives packet labels from secmarks or NetLabel, performs receive checks in `smack_socket_sock_rcv_skb()`, and preserves peer labels for `SO_PEERSEC`.

IPC and key hooks assign object labels at allocation and convert kernel command-specific permissions into Smack access masks. Audit hooks map audit subject/object user fields to Smack labels and match by stable label pointer identity.

## Dependencies

- Kernel LSM, VFS, fs_context, xattr, credential, task, IPC, key, audit, notification, and io_uring APIs.
- Networking headers and subsystems: IPv4, IPv6, TCP/UDP parsing, NetLabel, CIPSO, secmark, socket security blobs, and optional IPv6 port/SECMARK configuration.
- Smack-local definitions from `smack.h`, plus functions and globals implemented in other Smack files such as known-label management, rule evaluation, logging, netlabel attribute population, smackfs initialization, and netfilter initialization.
- Config guards include `CONFIG_SECURITY_SMACK_BRINGUP`, `CONFIG_IPV6`, `SMACK_IPV6_PORT_LABELING`, `SMACK_IPV6_SECMARK_LABELING`, `CONFIG_NETWORK_SECMARK`, `CONFIG_KEYS`, `CONFIG_KEY_NOTIFICATIONS`, `CONFIG_WATCH_QUEUE`, `CONFIG_AUDIT`, and `CONFIG_IO_URING`.

## Integration Points

- Registered directly with the LSM framework through `security_add_hooks()` and `DEFINE_LSM`.
- Shares policy state with smackfs: policy rules, relabel lists, ptrace mode, syslog label, network ambient label, IPv4/IPv6 host labels, and CIPSO settings are updated from `smackfs.c` and consumed here.
- Calls `init_smk_fs()` for the user-visible smackfs filesystem and `smack_nf_ip_init()` for secmark-setting netfilter hooks.
- Integrates with NetLabel for on-wire IPv4 labels and with skb secmark for packet labeling.
- Exposes security contexts through LSM secctx/secid/lsmprop APIs for audit, networking, NFS/overlayfs, and userspace interfaces.

## Risks

- The file spans many kernel subsystems; a label-state or access-mask mistake can silently affect VFS, IPC, network, task, or key behavior.
- Concurrency is subtle: rule lists and host-label lists are RCU-read, while writes happen elsewhere under mutexes.
- Mount and xattr paths must distinguish trusted and untrusted filesystems; incorrect default/root handling could allow mislabeled objects.
- Network checks combine NetLabel, secmark, ambient labels, single-label hosts, and optional IPv6 mechanisms; precedence errors can change packet acceptance.
- The file contains compatibility and special-case filesystem logic in `smack_d_instantiate()`, which is easy to break when filesystem behavior changes.
- Bringup/unconfined modes intentionally relax enforcement for diagnostics and can hide policy problems if enabled unexpectedly.

## Test and Build Signals

- Build coverage depends on a Smack-enabled kernel with combinations of `CONFIG_SECURITY_SMACK`, `CONFIG_AUDIT`, `CONFIG_IPV6`, `CONFIG_NETWORK_SECMARK`, `CONFIG_KEYS`, `CONFIG_WATCH_QUEUE`, and `CONFIG_IO_URING`.
- Useful compile signals include successful LSM hook prototype matching, xattr-slot count consistency, and no missing optional-symbol references under disabled configs.
- Runtime signals include Smack boot messages, creation of `/sys/fs/smackfs`, correct labeling of newly created files and sockets, expected denial/audit records, NetLabel/CIPSO configuration success, and `SO_PEERSEC` results for sockets.
- Focused behavior tests should cover file xattrs, transmuting directories, exec-label transitions, mmap-label restrictions, ptrace modes, IPC access, Unix-domain sockets, IPv4 NetLabel/secmark receive/send paths, and overlayfs copy-up label propagation.
