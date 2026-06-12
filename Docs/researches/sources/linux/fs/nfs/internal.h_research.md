# Research: sources/linux/fs/nfs/internal.h

## Purpose
`internal.h` is the central private interface for the NFS client implementation. It collects mount context definitions, client/server allocation hooks, page I/O and commit helpers, namespace helpers, localio declarations, version-specific XDR procedure exports, and many small inline utilities shared by the NFS files in this subset.

## Important APIs/Data Structures
- `struct nfs_client_initdata` carries RPC client setup inputs such as server address, protocol, NFS subversion, net namespace, timeout policy, credentials, transport security, and connection retry timeouts.
- `struct nfs_fs_context` stores parsed mount/submount state: flags, sizes, security flavors, mount server and NFS server addresses, the selected `nfs_subversion`, mount filehandle, cloned mount metadata, and resulting `nfs_server`.
- `struct nfs_mount_request` is the MOUNT protocol request consumed by `nfs_mount()`.
- Localio declarations are gated by `CONFIG_NFS_LOCALIO`, with fallbacks returning disabled/no-op behavior.
- Inline helpers cover open flag conversion, mountpoint attribute marking, I/O size normalization, NFS error fatality, stateid hashing, folio length, unstable writeback accounting, suid/sgid removal rules, port selection, and direct I/O state checks.

## Control Flow
This header does not own a runtime flow, but it defines cross-file call paths. Mount setup builds `nfs_fs_context`, calls `nfs_mount()` or server creation helpers, then selects version operations through `struct nfs_subversion`. File I/O callers use `nfs_start_io_*()` and `nfs_end_io_*()` from `io.c`, page I/O passes through the declared pagelist/read/write hooks, and submount paths use `nfs_path()`, `nfs_submount()`, and `nfs_do_submount()` from `namespace.c`.

## Dependencies
It includes NFSv4 declarations, fs context, security, CRC, SunRPC address support, NFS page, localio, and wait-bit headers. The file is intentionally broad and depends on major NFS core types such as `nfs_server`, `nfs_client`, `nfs_fattr`, `nfs_page`, `nfs_pgio_header`, `nfs_commit_data`, and RPC task/client structures.

## Integration Points
The listed files use this header as their shared contract. `mount_clnt.c` implements `nfs_mount()`, `io.c` implements the I/O exclusion helpers, `localio.c` implements local filehandle and local I/O entry points, `namespace.c` implements path/submount helpers, `nfs2xdr.c` and `nfs3xdr.c` export procedure arrays, and NFSv3/NFSv4.0 files plug version operations into the declarations here.

## Risks
Because this is a dense private header, changes can silently affect many NFS paths. Inline locking helpers such as `nfs_file_block_o_direct()` require the caller to hold `inode->i_rwsem` exclusively. Size and block helpers clamp values used by mount negotiation, so incorrect limits can cause performance or protocol regressions. Conditional stubs must match real localio semantics closely enough that non-localio builds do not diverge unexpectedly.

## Test/Build Signals
Useful build signals are successful NFS client compilation across `CONFIG_NFS_V3_ACL`, `CONFIG_NFS_LOCALIO`, `CONFIG_NFS_V4`, `CONFIG_NFS_V4_2`, `CONFIG_PROC_FS`, and `CONFIG_MIGRATION` combinations. Runtime signals include successful v2/v3 mounts, submount traversal, direct and buffered I/O alternation, commit behavior, and absence of unresolved symbols from version modules.
