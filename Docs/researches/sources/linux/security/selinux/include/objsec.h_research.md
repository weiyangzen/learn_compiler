# Research: sources/linux/security/selinux/include/objsec.h

## Purpose
`objsec.h` defines SELinux security blobs for kernel objects and inline accessors for retrieving those blobs from LSM-managed storage. It is the shared data model used by SELinux hooks to attach SIDs, classes, and cached decisions to credentials, tasks, inodes, files, sockets, IPC objects, keys, Infiniband objects, BPF objects, perf events, and superblocks.

## Important APIs/Data Structures
Core structures include `cred_security_struct`, `task_security_struct`, `inode_security_struct`, `file_security_struct`, `backing_file_security_struct`, `superblock_security_struct`, `msg_security_struct`, `ipc_security_struct`, `netif_security_struct`, `netnode_security_struct`, `netport_security_struct`, `sk_security_struct`, `tun_security_struct`, `key_security_struct`, `ib_security_struct`, `pkey_security_struct`, `bpf_security_struct`, and `perf_event_security_struct`. Inline accessors include `selinux_cred()`, `selinux_task()`, `selinux_file()`, `selinux_backing_file()`, `selinux_inode()`, `selinux_msg_msg()`, `selinux_ipc()`, `current_sid()`, `selinux_superblock()`, `selinux_key()`, `selinux_sock()`, `selinux_tun_dev()`, `selinux_ib()`, `selinux_perf_event()`, and BPF-specific accessors.

## Control Flow
There is little active control flow. Hook implementations use these inline accessors to compute blob addresses by adding offsets from the global `selinux_blob_sizes`. `current_sid()` reads the current credential SID. `task_avdcache_permnoaudit()` validates task-local no-audit cache entries against the current AVC policy sequence number.

## Dependencies
The header depends on many kernel object definitions, including list, sched, fs, binfmt, networking namespace, spinlock, LSM hooks, message queues, and BPF headers. Local dependencies are `flask.h` and `avc.h`.

## Integration Points
`hooks.c` defines `selinux_blob_sizes` to match the structure sizes declared here and uses these blobs in nearly every hook. Network cache headers refer to the network structures declared here. `ibpkey.c` stores `pkey_security_struct` inside its cache entries.

## Risks
Blob offsets must match `selinux_blob_sizes`; mismatches corrupt unrelated LSM state. Some accessors are conditional on feature configs, so callers must stay inside matching `#ifdef`s. `selinux_inode()` can return `NULL` for missing inode security, so callers must handle that path where possible. Cached permission state must be invalidated by policy sequence changes.

## Test/Build Signals
Signals include LSM blob allocation correctness at boot, KASAN/UBSAN cleanliness, SELinux hook coverage across all object types, policy reload invalidating cached decisions, and compile coverage for optional keys, BPF, perf, Infiniband, and networking features.
