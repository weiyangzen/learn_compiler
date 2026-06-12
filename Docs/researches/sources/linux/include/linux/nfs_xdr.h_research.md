# Research: sources/linux/include/linux/nfs_xdr.h

## Purpose
Defines the bulk of NFS client XDR-facing argument/result structures and protocol operation vectors for NFSv2, v3, v4, pNFS, NFSv4.2, ACLs, layout operations, read/write/commit, directory operations, copy/clone, and xattrs.

## Important APIs/Data Structures
Core structures include `nfs_fattr`, `nfs_fsinfo`, `nfs_fsstat`, `nfs_pathconf`, NFSv4 sequence/session/layout structures, open/close/lock/delegation structures, read/write/commit structures, directory/create/setattr/link/symlink structures, ACL get/set structures, NFSv3 args/results, NFSv4 args/results, NFSv4.1 session/security state, NFSv4.2 fallocate/copy/seek/xattr structures, `nfs_page_array`, `nfs_pgio_header`, `nfs_commit_info`, `nfs_commit_data`, unlink/rename data, and the `nfs_rpc_ops` operation vector. Inline helpers encode/decode fixed opaque XDR data.

## Control Flow
NFS protocol implementations fill an args structure, pass it through an `nfs_rpc_ops` method to encode/send an RPC, decode into a result structure, then update inode/page/cache state. Page I/O and commit structures connect RPC completion back to NFS writeback/read paths.

## Dependencies
Depends on NFS protocol headers, SUNRPC/XDR types, page/folio I/O types, security labels, pNFS layout concepts, net namespaces, fs contexts, and conditional NFSv4/NFSv4.2 configs.

## Integration Points
This is the main typed contract between high-level NFS filesystem code and per-version RPC/XDR implementations. It integrates with `nfs_page.h`, `nfs_fs.h`, pNFS layout drivers, ACL code, NFSv4 state management, copy offload, and mount/client initialization.

## Risks
Many structures mirror wire-format semantics and must match encoder/decoder expectations. Conditional duplicate/fallback structures for disabled configs must stay ABI-compatible for callers. Length, bitmap, stateid, and verifier fields are correctness-critical.

## Test/Build Signals
Build NFSv2/v3/v4/v4.2, pNFS, ACL, and xattr combinations. Tests should cover each major RPC family: getattr/access/read/write/commit/readdir/create/remove/rename, v4 open/lock/session/layout, v4.2 copy/clone/seek/xattr, ACLs, and error decoding.
