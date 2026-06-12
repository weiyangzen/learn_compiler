# Research: sources/linux/fs/smb/client/cifsglob.h

## Purpose

`cifsglob.h` is the main shared object-model header for the CIFS/SMB client. It defines global constants, connection/session/tree/file/inode structures, protocol operation dispatch tables, mount and security enums, request/response state, credit helpers, cache/oplock helpers, global externs, lock-ordering documentation, and numerous inline utilities used across the client.

## Important APIs/Data Structures

- State and policy enums: `statusEnum`, `ses_status_enum`, `tid_status_enum`, `securityEnum`, `upcall_target_enum`, `cifs_reparse_type`, and `cifs_symlink_type`.
- Crypto/session structs: `session_key`, `cifs_secmech`, `ntlmssp_auth`, `cifs_calc_sig_ctx`.
- Request abstractions: `struct smb_rqst`, `struct mid_q_entry`, callback typedefs, response buffer type flags, send/receive request flags, operation flags, and `struct cifs_credits`.
- Dialect polymorphism: `struct smb_version_operations` is the large function-pointer table for SMB1/SMB2/SMB3 operations including negotiate, session setup, tree connect, open/close, IO, directory enumeration, ACLs, copy/clone, encryption/compression transforms, reparse points, and fiemap/llseek.
- Core object hierarchy: `TCP_Server_Info` for a transport/server, `cifs_ses` for an authenticated session, `cifs_tcon` for a tree connection/share, `tcon_link` for per-superblock tcon references, `cifsFileInfo` for an open file, and `cifsInodeInfo` for CIFS inode state.
- Metadata structs: `cifs_fattr`, `cifs_open_info_data`, `cifs_open_parms`, `cifs_fid`, `cifs_search_info`, `cifs_io_request`, `cifs_io_subrequest`, `dfs_info3_param`, and `cifs_mount_ctx`.
- Global externs mirror definitions in `cifsfs.c`: module knobs, counters, workqueues, mempools, protocol operations, and the TCP session list/lock.

## Control Flow

- Inline helpers dispatch operations through the current dialect table: credits, MID allocation/reversion, cache state checks, directory separators, session/tcon checks, and reconnect queueing.
- The CIFS object model flows from server to session to tree connection to open file and inode; many functions use helper macros such as `CIFS_SB()` and `CIFS_I()` to recover containing CIFS state from VFS objects.
- Reconnect helpers queue delayed work on `cifsiod_wq` with bounded backoff.
- Cache helpers derive read/write/handle caching from inode oplock flags and mount flags.
- MID callback execution clears the callback under `mid_lock` and then invokes it exactly once outside the lock.

## Dependencies

- Includes Linux networking, memory, scatterlist, workqueue, netfs, locks, and filelock headers.
- Includes `cifs_fs_sb.h`, `cifsacl.h`, mount UAPI flags, common SMB globals/PDU/FSCC headers, and local SMB1/SMB2 PDU headers.
- `CONFIG_*` sections expose optional DFS, SWN, fscache, RDMA, stats, SMB1 legacy, and debug fields.

## Integration Points

- Nearly every CIFS client implementation file includes this header for shared types and globals.
- `cifsfs.c` defines the global symbols by including it with `DECLARE_GLOBALS_HERE`.
- `cifsproto.h` consumes these structures in function prototypes and inline wrappers.
- Dialect-specific files populate `smb21_operations`, `smb30_operations`, `smb311_operations`, and related values declared here.
- Transport code, reconnect code, file IO, inode code, ACL code, DFS code, and cache code all share the lock-ordering and refcount contracts documented here.

## Risks

- This header is a high-blast-radius contract; layout or semantic changes can affect the whole CIFS module.
- Lock ordering is explicitly documented because server/session/tcon/file/inode/MID locks can deadlock if acquired out of order.
- Many fields are protected by specific locks or atomics; lockless additions must respect existing synchronization notes.
- `struct smb_version_operations` must remain coherent across all dialect implementations, with NULL checks at call sites for optional operations.
- Mount flag masks affect superblock reuse; missing a flag can incorrectly share or split mounts.

## Test/Build Signals

- Compiles transitively with almost all CIFS client objects under `CONFIG_CIFS`.
- Optional fields and externs are exercised by matrix builds with legacy SMB1, DFS, SWN, RDMA, fscache, debug, and stats options toggled.
- Runtime validation should stress reconnect, multichannel, credits, oplock/lease transitions, file close deferral, copy/clone, ACLs, DFS referrals, and module unload.
- Static analysis and lockdep are especially valuable because many correctness properties are synchronization contracts rather than local algorithms.
