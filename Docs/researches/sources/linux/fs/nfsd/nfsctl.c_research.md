# Research: sources/linux/fs/nfsd/nfsctl.c

## Purpose
`nfsctl.c` implements the in-kernel NFSD administrative control plane. It backs the `nfsd` pseudo-filesystem transaction files, the legacy `/proc/fs/nfs/exports` view, and generic-netlink commands used to configure NFSD threads, protocol versions, listeners, pool mode, filehandle signing keys, and runtime status reporting.

## Important APIs/Data Structures
- `write_op[]` maps pseudo-file inode numbers to transaction handlers such as `write_threads`, `write_versions`, `write_ports`, and `write_v4_end_grace`.
- `transaction_ops` wraps `simple_transaction_*` so writes produce stateful readback replies.
- `nfsd_files[]` in `nfsd_fill_super` defines the `nfsd` filesystem entries: `exports`, `threads`, `pool_threads`, `versions`, `portlist`, `max_block_size`, v4 lease/grace files, reply cache stats, and filecache stats.
- Export/client debug filesystem helpers include `nfsd_client_mkdir`, `nfsd_client_rmdir`, and `get_nfsdfs_client`.
- Netlink entry points include `nfsd_nl_threads_set_doit`, `nfsd_nl_version_set_doit`, `nfsd_nl_listener_set_doit`, `nfsd_nl_rpc_status_get_dumpit`, and pool mode get/set handlers.
- Per-network-namespace setup is owned by `nfsd_net_init`/`nfsd_net_exit` through `pernet_operations nfsd_net_ops`.

## Control Flow
Admin writes enter `nfsctl_transaction_write`, which validates the pseudo-file inode, copies user input through `simple_transaction_get`, dispatches through `write_op[]`, and stores the reply with `simple_transaction_set`. Zero-length reads synthesize a zero-length write so configuration files can report current state.

The text control handlers parse whitespace or qword-escaped arguments, trace the request, then call service-layer helpers under `nfsd_mutex` when shared NFSD state is changed. Examples include `write_threads` calling `nfsd_svc`, `write_pool_threads` calling `nfsd_set_nrthreads`, `write_versions` changing `nfsd_vers`/`nfsd_minorversion`, and `write_ports` creating listeners from either file descriptors or transport names.

The netlink path mirrors the pseudo-file path with structured attributes. Thread setup can also set grace time, lease time, server scope, minimum thread count, and optional filehandle signing key before calling `nfsd_svc`. Listener setup preserves matching existing sockets, refuses removal while worker threads are active, destroys stale listeners when stopped, and creates missing transports.

Module initialization runs debugfs, v4 slab/pNFS/reply-cache setup, lockd callbacks, export workqueues, pernet registration, client tracking notifier, laundromat workqueue, filesystem registration, netlink family registration, proc exports, and localio hooks. Exit unwinds the same subsystems in reverse.

## Dependencies
- SUNRPC service, socket, netlink, rpcbind, and stats infrastructure.
- NFSD internals: `nfsd.h`, `cache.h`, `state.h`, `netns.h`, `pnfs.h`, `filecache.h`, `trace.h`, and generated `netlink.h`.
- Lock manager hooks through `lockd`, GSS/rpc_pipefs for auth-related exports, and optional localio support.
- VFS/simplefs helpers for pseudo-filesystem construction and per-client debug directories.

## Integration Points
- Calls into `nfssvc.c` for service creation, thread management, version flags, and teardown.
- Calls into export/cache/idmap/stat subsystems during net namespace initialization and proc export display.
- Exposes live request state for userspace through `NFSD_CMD_RPC_STATUS_GET`, using `rq_status_counter` synchronization maintained by `nfsd_dispatch`.
- Provides the filehandle signing key consumed by `nfsfh.c` when `NFSEXP_SIGN_FH` exports compose or verify filehandles.

## Risks
- Many configuration changes are valid only while the service is stopped; missed `-EBUSY` checks could permit inconsistent `svc_serv` sizing or protocol tables.
- Listener replacement is sensitive to lock ordering between `nfsd_mutex` and `sv_lock`; removal is deliberately blocked when threads are active.
- Text parsers depend on newline termination and qword tokenization, so malformed admin input must not partially update state.
- Netlink dump of live requests relies on `rq_status_counter` acquire/release sequencing to avoid reporting unstable request fields.
- `write_unlock_fs` contains an explicit comment that filesystem sanity checks are weak, so lock/state revocation can be broader than intended if the path is ambiguous.

## Test/Build Signals
- Build coverage depends on options such as `CONFIG_NFSD_V4`, `CONFIG_PROC_FS`, `CONFIG_SUNRPC_GSS`, `CONFIG_NFSD_LEGACY_CLIENT_TRACKING`, and `CONFIG_NFS_LOCALIO`.
- Runtime smoke signals include mounting the `nfsd` filesystem, reading/writing `threads`, `pool_threads`, `versions`, `portlist`, and `max_block_size`, and checking `/proc/fs/nfs/exports`.
- Netlink tests should cover thread get/set, version get/set, listener get/set, pool mode get/set, and rpc-status dump while requests are in flight.
