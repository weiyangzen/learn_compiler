# Research: sources/linux/fs/nfs_common/nfslocalio.c

## Purpose
This file implements shared NFS LOCALIO support, allowing an NFS client and co-located NFSD server to bypass RPC for filehandle opens and local I/O while preserving module and namespace lifetime safety.

## Important APIs/data structures
- `nfs_uuid_init`, `nfs_uuid_begin`, `nfs_uuid_end`, and `nfs_uuid_is_local` manage LOCALIO UUID discovery.
- `nfs_localio_enable_client`, `nfs_localio_disable_client`, and `nfs_localio_invalidate_clients` manage client LOCALIO state.
- `nfs_open_local_fh` and `nfs_close_local_fh` open/close local NFSD file references for an NFS filehandle.
- Global `nfs_uuids` tracks probing UUIDs; per-client `nfs_uuid_t` tracks namespace, auth domain, files, and list lock.
- `nfs_to` is an exported pointer table of NFSD LOCALIO operations.

## Control flow
An NFS client begins by generating and publishing a UUID on the global list. NFSD recognizes the UUID and calls `nfs_uuid_is_local`, moving it to the NFSD net namespace local-client list, taking module/domain references, and assigning the namespace pointer under RCU. Open requests use `nfs_open_local_fh` to safely get an NFSD net reference, call NFSD operations, and add the file to the UUID's tracked file list. Disable/invalidate paths clear the namespace pointer, close all tracked local files, remove the client from local lists, and drop the NFSD module reference.

## Dependencies
The file depends on NFS client structures, NFSD LOCALIO operation callbacks, RCU, spinlocks, wait-var synchronization, auth domain references, module references, list management, UUID generation, and LOCALIO tracepoints.

## Integration points
NFS client read/write/commit/open paths can request local filehandles through these helpers. NFSD localio code initializes `nfs_to` and calls `nfs_uuid_is_local` during handshake. Sysfs reports LOCALIO state through `nfs_server_is_local` in `sysfs.c`.

## Risks
Lifetime ordering is central: `uuid->net` is not a counted reference, so `nfsd_net_try_get` and RCU must be paired correctly. File close can race with client invalidation, using `nfl->nfs_uuid` as a handoff/wait condition. Lock ordering is documented and must not be inverted. `nfs_to` is a function pointer table whose safety relies on holding an NFSD module reference after a successful handshake.

## Test/build signals
Build signal is `CONFIG_NFS_COMMON_LOCALIO_SUPPORT` and matching NFSD LOCALIO support. Runtime validation should cover local handshake, open/close local filehandles, client disable during active files, net namespace invalidation, NFSD module reference behavior, fallback when LOCALIO is unavailable, and enable/disable trace events.
