# Research: sources/linux/fs/nfs_common/nfs_ssc.c

## Purpose
This file provides a shared registration table through which NFSD server-side-copy code can call selected NFS client operations without directly coupling to client module internals.

## Important APIs/data structures
- `nfs_ssc_client_tbl` is the exported global operation table.
- `nfs42_ssc_register` and `nfs42_ssc_unregister` install/remove NFSv4.2 client SSC operations when enabled.
- `nfs_ssc_register` and `nfs_ssc_unregister` install/remove generic NFS client SSC operations when enabled; otherwise they are exported no-ops.

## Control flow
Registration functions assign operation pointers into `nfs_ssc_client_tbl`. Unregistration functions clear a pointer only if the caller matches the currently registered pointer, preventing accidental removal of another provider.

## Dependencies
The file depends on `linux/nfs_ssc.h`, NFS client headers for operation types, module exports, and `CONFIG_NFS_V4_2`.

## Integration points
NFS client module initialization registers its SSC callbacks; NFSD inter-server copy code consults `nfs_ssc_client_tbl` to read from a source server. `super.c` registers a small client operation table for superblock deactivation when NFSv4.2 is enabled.

## Risks
The table is global and pointer-based; lifetime must be coordinated with module load/unload. Without `CONFIG_NFS_V4_2`, registration is intentionally a no-op, so callers must tolerate missing SSC support.

## Test/build signals
Build signals include both `CONFIG_NFS_V4_2_SSC_HELPER` and non-NFSv4.2 configurations. Runtime validation should exercise NFSv4.2 inter-server COPY with registered client callbacks and module unload paths that unregister cleanly.
