# Research: sources/linux/include/linux/nfslocalio.h

## Purpose
Declares Linux-private NFS LOCALIO support that lets NFS client code detect local NFS server instances and exchange local file handles/operations without normal network I/O.

## Important APIs/Data Structures
`nfs_uuid_t` stores a UUID with list/refcount/sync state. LOCALIO-enabled APIs initialize/begin/end UUID use, test locality, enable/disable/invalidate clients, close local file handles, initialize nfsd localio ops, and open local file handles. `nfsd_localio_operations` contains callbacks for net get/put, file get/put, open file, and UUID locality checks. Inline helpers safely call optional ops and clear RCU local file pointers.

## Control Flow
Client setup probes server locality using UUID state. If local, operations can open local nfsd file handles and later put/close them through registered nfsd callbacks. Disabled configs provide no-op stubs.

## Dependencies
Depends on UUID, lists, spinlocks, RCU, NFS client/local file structures, net namespace, nfsd file types, and LOCALIO config.

## Integration Points
Connects NFS client structures in `nfs_fs.h`/`nfs_fs_sb.h` with nfsd-provided local file operations.

## Risks
This crosses client/server ownership boundaries in one kernel, so net namespace and file references must be exact. Optional `nfs_to` operations can be absent. RCU pointer clearing in local file handles must prevent stale nfsd file use.

## Test/Build Signals
Build with and without `CONFIG_NFS_LOCALIO`. Tests should probe local/nonlocal UUIDs, enable/disable clients, open/close local file handles, invalidate clients, and unload/reload nfsd localio providers.
