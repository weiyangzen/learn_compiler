# Research: sources/linux/fs/nfsd/localio.c

## Purpose
`localio.c` connects NFSD to the NFS localio mechanism, allowing a local NFS client to bypass the network stack and access server files through validated NFSD filehandles.

## Important APIs/Data Structures
- `nfsd_open_local_fh()` maps a local NFS filehandle and client credentials to an acquired `struct nfsd_file`.
- `nfsd_file_dio_alignment()` exposes direct-I/O alignment attributes from a cached NFSD file.
- `nfsd_localio_ops` registers NFSD callbacks for the NFS client side.
- `nfsd_localio_ops_init()` installs the operations in the shared `nfs_to` pointer.
- `localio_version1` defines the hidden LOCALIO RPC version with NULL and `UUID_IS_LOCAL` procedures.
- `struct localio_uuidarg` holds a decoded UUID for the `UUID_IS_LOCAL` procedure.

## Control Flow
For local file opens, the code validates filehandle length, pins the target `struct net`, checks whether another thread already installed a cached `nfsd_file`, constructs a `svc_fh`, derives NFSD may flags from requested file mode, maps client credentials to service credentials, and calls `nfsd_file_acquire_local()`. On success it installs the file atomically with `cmpxchg()` and handles races by returning the already-installed object while dropping extra file and net references.

The hidden RPC procedure `UUID_IS_LOCAL` decodes a fixed UUID, then records or validates local clients through `nfs_uuid_is_local()` against the per-net local client list.

## Dependencies
- Localio and NFS client interfaces from `<linux/nfslocalio.h>`, `<linux/nfs_fs.h>`, and `<linux/nfs_xdr.h>`.
- NFSD filecache, VFS, export cache, service auth, and net namespace helpers.
- RCU pointer operations and network namespace reference helpers.

## Integration Points
- The NFS client calls the registered `nfsd_localio_operations` to open and release local NFSD-backed files.
- `nfsd_net` stores `local_clients` and `local_clients_lock` when localio is enabled.
- Filecache direct-I/O alignment is passed back to local clients.

## Risks
- Localio bypasses connection-based authorization by design; correctness relies on credential mapping and `fh_verify_local()`.
- Reference ownership is delicate: successful opens involve both `nfsd_file` and `nfsd_net` references, including extra references for installed RCU pointers.
- Atomic install races must not leak references or return an object whose refcount reached zero.
- Hidden RPC procedure state must be invalidated during net namespace shutdown.

## Test/Build Signals
- Requires `CONFIG_NFS_LOCALIO` build coverage.
- Runtime tests should cover local client discovery, repeated concurrent opens of the same filehandle, read/write mode may flags, direct-I/O alignment reporting, and shutdown invalidation.
