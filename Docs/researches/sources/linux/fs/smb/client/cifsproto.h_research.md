# Research: sources/linux/fs/smb/client/cifsproto.h

## Purpose

`cifsproto.h` is the central function-prototype and inline-helper header for the CIFS/SMB client. It publishes cross-file APIs for buffer pools, XID tracing, path construction, transport send/receive, reconnect, inode and file management, ACL/idmap, mount/session/tree setup, crypto/authentication, DFS, multichannel, reparse handling, scatter-gather encryption support, and utility wrappers.

## Important APIs/Data Structures

- Buffer APIs: `cifs_buf_get/release`, `cifs_small_buf_get/release`, and `free_rsp_buf`.
- XID macros: `get_xid()` and `free_xid()` wrap `_get_xid/_free_xid`, debug logging, and SMB tracepoints.
- Transport APIs: `cifs_call_async`, `cifs_send_recv`, `compound_send_recv`, `__smb_send_rqst`, `wait_for_response`, `wait_for_free_request`, `cifs_wait_mtu_credits`, and socket read/discard helpers.
- Mount/session/tcon APIs: `cifs_setup_cifs_sb`, `cifs_mount`, `cifs_umount`, `cifs_get_tcp_session`, `cifs_get_smb_ses`, `cifs_tree_connect`, `cifs_negotiate_protocol`, and `cifs_setup_session`.
- File/inode APIs: readable/writable file lookup, fileinfo lifecycle, inode info queries, fattr conversion, setattr, locking, deferred close, persistent handle reopen, and file deletion marking.
- ACL/idmap APIs: `init_cifs_idmap`, `sid_to_id`, `cifs_acl_to_fattr`, `id_mode_to_cifs_acl`, `get_cifs_acl`, `set_cifs_acl`, and POSIX ACL VFS hooks.
- Crypto/auth APIs: `setup_ntlmv2_rsp`, `calc_seckey`, `cifs_crypto_secmech_release`, `__cifs_calc_signature`, and SMB3 signing-key generation.
- Inline helpers include `alloc_dentry_path`, `free_dentry_path`, `send_cancel`, `get_dfs_path` fallback, `cifs_create_options`, MID ref helpers, `cifs_free_open_info`, traced `smb_EIO*`, `cifs_get_num_sgs`, `cifs_sg_set_buf`, and readable/writable-file convenience wrappers.

## Control Flow

- This header does not implement full workflows, but its inline helpers shape common control flow. XID macros surround networked operations with tracing and logging. `send_cancel()` dispatches only when the dialect provides a cancel op. `get_dfs_path()` compiles to DFS cache lookup or a no-op fallback depending on config. `cifs_create_options()` adds backup intent when mount credentials allow it.
- Scatter-gather helpers compute and populate SG entries for encrypted/transform requests, including vmalloc/module-address handling and user-iterator rejection.
- MID helpers centralize reference counting and release callbacks for pending requests.

## Dependencies

- Includes `linux/nls.h`, `linux/ctype.h`, `cifsglob.h`, `trace.h`, optional `dfs_cache.h`, and `smb1proto.h`.
- Depends on many types declared in `cifsglob.h`, VFS headers included indirectly, SMB ACL types, netfs types, and trace event definitions.
- Conditional behavior depends on `CONFIG_CIFS_DFS_UPCALL` and legacy SMB1 support included via `smb1proto.h`.

## Integration Points

- Used by nearly every `.c` file in the CIFS client to call functionality implemented elsewhere.
- Binds implementation files together without requiring each file to include every sibling header directly.
- Trace/error helpers connect ordinary error returns to `trace_smb3_*` events.
- Transport, session setup, ACL, mount, inode, DFS, multichannel, and reparse subsystems all expose their cross-module contracts here.

## Risks

- Prototype drift against implementations or VFS API changes will cause build failures across the module.
- The `free_xid()` macro assumes an in-scope variable named `rc`; callers must follow that convention or fail to compile.
- Inline SG helpers enforce iterator assumptions for encryption; callers passing user-backed or pinning iterators trigger warnings and `-EIO`.
- Broad inclusion of `cifsglob.h` means small changes can cause large rebuilds and subtle dependency cycles.

## Test/Build Signals

- Built transitively under `CONFIG_CIFS`; no standalone object is produced.
- Compile coverage is broad because this header declares APIs for most CIFS objects.
- Runtime signals are indirect: tracepoint enter/exit pairs around XIDs, transport cancellation, DFS enabled/disabled behavior, encrypted-request SG setup, ACL operations, reconnect handling, and file open lookup behavior.
