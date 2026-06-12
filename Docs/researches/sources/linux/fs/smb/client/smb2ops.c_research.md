# Research: sources/linux/fs/smb/client/smb2ops.c

## Purpose

`smb2ops.c` supplies the SMB2-family dialect operation layer for the Linux CIFS/SMB client. It adapts generic CIFS VFS/session/file workflows to SMB2, SMB2.1, SMB3.0, and SMB3.1.1 wire operations by defining helper routines and populating `struct smb_version_operations` and `struct smb_version_values` tables.

The file is not a standalone protocol implementation. Most packet construction, transport, parsing, and VFS-facing helpers are delegated to functions declared in the included CIFS/SMB2 headers. This file composes those lower-level routines into dialect-specific behavior: credit management, negotiation sizing, multichannel interface discovery, compound open/query/close requests, lease/oplock translation, server-side copy/clone, sparse/fallocate handling, encrypted transform send/receive, ACL/EA passthrough, DFS referral IOCTLs, special node creation, and dialect capability tables.

## Important APIs and Data Structures

The central exported objects are:

- `smb20_operations`, guarded by `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, for SMB 2.0.
- `smb21_operations` for SMB 2.1.
- `smb30_operations` for SMB 3.0 and 3.0.2 style behavior.
- `smb311_operations` for SMB 3.1.1, including POSIX queryfs/mkdir hooks when supported.
- `smb20_values`, `smb21_values`, `smb3any_values`, `smbdefault_values`, `smb30_values`, `smb302_values`, and `smb311_values`, which advertise dialect IDs, negotiate capabilities, header sizes, signing flags, lock constants, and create lease context sizes.

Key helper APIs implemented here include:

- Credit and MID helpers: `smb2_add_credits`, `smb2_set_credits`, `smb2_get_credits_field`, `smb2_wait_mtu_credits`, `smb2_adjust_credits`, `smb2_get_next_mid`, `smb2_revert_current_mid`, and `smb2_find_mid`.
- Negotiation helpers: `smb2_need_neg`, `smb2_negotiate`, `smb2_negotiate_wsize`, `smb2_negotiate_rsize`, `smb3_negotiate_wsize`, and `smb3_negotiate_rsize`.
- Compound request helpers: `smb2_set_next_command`, `smb2_set_related`, `smb2_set_replay`, `smb2_query_info_compound`, `smb2_ioctl_query_info`, and `smb2_query_dir_first`.
- File operation wrappers: `smb2_sync_read`, `smb2_sync_write`, `smb2_flush_file`, `smb2_close_file`, `smb2_close_getattr`, `smb2_set_file_size`, `smb2_copychunk_range`, `smb2_duplicate_extents`, and `smb3_fallocate`.
- Lease/oplock helpers: `smb2_set_oplock_level`, `smb21_set_oplock_level`, `smb3_set_oplock_level`, `smb2_downgrade_oplock`, `smb3_downgrade_oplock`, `smb2_create_lease_buf`, `smb3_create_lease_buf`, `smb2_parse_lease_buf`, and `smb3_parse_lease_buf`.
- Encryption helpers: `smb3_init_transform_rq`, `smb3_receive_transform`, `smb3_handle_read_data`, `crypt_message`, `decrypt_raw_data`, and the offload worker `smb2_decrypt_offload`.
- Metadata and administration helpers: `SMB3_request_interfaces`, `smb3_enum_snapshots`, `smb3_notify`, `smb2_get_dfs_refer`, ACL helpers, optional EA helpers under `CONFIG_CIFS_XATTR`, and special-node creation helpers.

Important structures used or filled by this file include `struct TCP_Server_Info`, `struct cifs_ses`, `struct cifs_tcon`, `struct cifsFileInfo`, `struct cifs_fid`, `struct cifsInodeInfo`, `struct smb_rqst`, `struct mid_q_entry`, `struct cifs_credits`, `struct smb2_hdr`, `struct smb2_transform_hdr`, `struct smb_version_operations`, `struct smb_version_values`, `struct cifs_server_iface`, and several SMB FSCTL request/response structures.

## Control Flow

Initialization flow is table driven. Higher-level mount/session code selects a dialect and then calls through the operation table populated at the bottom of this file. SMB2.1, SMB3.0, and SMB3.1.1 share many functions but differ in negotiate sizing, lease context format, signing key generation, encryption support, fallocate support, multichannel interface queries, close-with-getattr, duplicate extents, and POSIX queryfs/mkdir hooks.

Credit flow is guarded by `server->req_lock`. Responses return credits through `smb2_add_credits`, which updates the selected credit bucket, decrements `in_flight`, rebalances normal/echo/oplock credits with `change_conf`, wakes `server->request_q`, and logs reconnect anomalies. Large reads/writes reserve multiple credits through `smb2_wait_mtu_credits`; later `smb2_adjust_credits` can return excess credits if the actual transfer shrinks.

MID flow uses `server->current_mid` under `mid_counter_lock` and matches responses in `__smb2_find_mid` by wire `MessageId`, command, and submitted state. Encrypted transform frames cannot be matched until decrypted because the SMB2 header is inside the transform payload.

Common metadata flows use compound SMB requests. `smb2_query_info_compound`, `smb2_ioctl_query_info`, `smb2_set_ea`, and `smb2_query_dir_first` build open plus query/ioctl/set-info plus close chains, mark `NextCommand`, mark related operations, optionally set replay flags after retryable failures, then send through `compound_send_recv`. Encryption-required tree connections add `CIFS_TRANSFORM_REQ`.

Filesystem feature flows generally wrap FSCTLs. Copy range requests first ask the source handle for a resume key, then send `FSCTL_SRV_COPYCHUNK_WRITE` in chunks bounded by `tcon->max_chunks`, `max_bytes_copy`, and `max_bytes_chunk`, shrinking those limits if the server asks. Clone uses `FSCTL_DUPLICATE_EXTENTS_TO_FILE` after checking `FILE_SUPPORTS_BLOCK_REFCOUNTING`. Snapshot enumeration, sparse marking, zeroing, allocated range queries, DFS referral lookup, and server interface discovery all use `SMB2_ioctl`.

Cache-sensitive range operations explicitly coordinate with local page/netfs state. Zero range, punch hole, collapse range, insert range, `SEEK_HOLE`/`SEEK_DATA`, and fiemap flush or invalidate page cache, wait for outstanding netfs I/O, update EOF through `SMB2_set_eof`, resize local inode/netfs/fscache state, and use server allocated-range queries where needed.

Encryption send flow builds a transform request in `smb3_init_transform_rq`, copies iterator data into folio queues where necessary, fills `struct smb2_transform_hdr`, and calls `crypt_message`. Receive flow detects transform headers, validates transform size, then either decrypts standard responses inline or uses the large encrypted read path. Large encrypted reads may be offloaded to `decrypt_wq`; the worker decrypts, finds/dequeues the MID, passes data to `handle_read_data`, and executes the callback.

## Dependencies

This file depends on Linux kernel VFS, memory, crypto, scatterlist, fiemap, folio queue, and socket/address types through headers such as `linux/pagemap.h`, `linux/vfs.h`, `linux/falloc.h`, `linux/scatterlist.h`, `crypto/aead.h`, `linux/fiemap.h`, and `linux/folio_queue.h`.

Local CIFS/SMB dependencies are extensive and include `cifsfs.h`, `cifsglob.h`, `cifsproto.h`, `smb2proto.h`, `smb2pdu.h`, `smb2glob.h`, `cifs_ioctl.h`, `smbdirect.h`, `fscache.h`, `fs_context.h`, `cached_dir.h`, `reparse.h`, and `../common/smb2status.h`. The implementation assumes packet constructors and protocol requests such as `SMB2_open_init`, `SMB2_query_info_init`, `SMB2_ioctl`, `SMB2_read`, `SMB2_write`, `SMB2_close`, `SMB2_lock`, `SMB2_negotiate`, and many dialect-specific helpers are provided elsewhere.

Compile-time feature dependencies include `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` for SMB 2.0 operation/value tables and SMB2 oplock read classification, `CONFIG_CIFS_XATTR` for EA list/get/set support, `CONFIG_CIFS_SMB_DIRECT` for RDMA-aware read/write size limits and read data length selection, `CONFIG_CIFS_DEBUG2` for detailed packet dumping and MID capture, `CONFIG_CIFS_STATS2` for receive timestamps, and `CONFIG_CIFS_DFS_UPCALL` for DFS error handling semantics.

## Integration Points

The most important integration point is the `server->ops` vector. Other CIFS client code calls generic operations such as `open`, `close`, `sync_read`, `queryfs`, `fallocate`, `receive_transform`, or `get_dfs_refer`; the selected SMB dialect table resolves those calls to functions in this file or to lower-level SMB2 helpers.

The file integrates with transport receive logic through `find_mid`, `check_receive`, `is_status_pending`, `is_session_expired`, `is_network_name_deleted`, `next_header`, and `receive_transform`. It integrates with the request scheduler through credits, `server->request_q`, `server->pending_mid_q`, MID callbacks, and reconnect instance tracking.

It integrates with VFS inode and page-cache state through `struct cifsInodeInfo`, `filemap_write_and_wait_range`, `truncate_pagecache_range`, `netfs_resize_file`, `netfs_wait_for_outstanding_io`, `fscache_resize_cookie`, `fiemap_fill_next_extent`, and `vfs_setpos`. These calls are concentrated in fallocate, hole/data seek, fiemap, zeroing, and range move operations.

It integrates with mount/session capabilities through `cifs_sb_info`, mount flags, `cifs_tcon` share attributes, negotiated server capabilities, SMB Direct state, multichannel interface lists, tree reconnect flags, and POSIX extension flags.

It also integrates with userspace-facing ioctls and metadata features: passthrough query/ioctl/set-info, snapshot enumeration, change notify, ACL get/set, xattrs when configured, DFS referrals, and SFU/reparse based special node creation.

## Risks

Credit accounting is correctness-critical. `smb2_add_credits`, `smb2_wait_mtu_credits`, and `smb2_adjust_credits` manipulate multiple credit buckets and `in_flight` state under locks while handling reconnect instances. Incorrect changes can deadlock requests, starve echoes or oplock breaks, overrun server credit limits, or return credits to an old connection instance.

Compound request construction is fragile. `smb2_set_next_command` must keep SMB headers 8-byte aligned and has a special path that flattens iovecs for encrypted compounds. Off-by-one lengths, missing `SMB2_FLAGS_RELATED_OPERATIONS`, or missing replay flags can cause server rejection, incorrect handle binding, or non-idempotent retry behavior.

User buffer handling in passthrough ioctls, snapshot enumeration, notify, ACLs, and EAs must continue to validate lengths and offsets before `copy_to_user` or buffer interpretation. Many response fields are server-controlled and require bounds checks such as `smb2_validate_iov`, `struct_size` checks, output length clamping, and response-size validation.

Encryption/decryption paths depend on scatterlist construction, iterator state restoration, AEAD nonce/auth sizes, session key lookup, and transform size validation. Mistakes can corrupt data, leak sensitive key material, break large encrypted reads, or leave MIDs in the wrong state after offloaded decryption failures.

Cache coherency is a recurring risk. Range modification helpers must flush dirty pages, invalidate local cache, wait for netfs I/O, and update inode/netfs/fscache sizes in the right order. Errors in collapse/insert/zero/punch flows can expose stale local data or diverge local EOF from server EOF.

Server capability handling is intentionally defensive because SMB servers vary. Sparse support may be marked broken after a failed FSCTL; copychunk limits may be dynamically reduced; interface lists may be empty or malformed; DFS referral calls retry only narrow cases; and SMB3.1.1 skips negotiate validation. Removing these compatibility paths can regress real servers.

Conditional compilation increases regression risk. Features behind `CONFIG_CIFS_XATTR`, `CONFIG_CIFS_SMB_DIRECT`, `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, and debug/stats configs need separate build coverage because the operation tables and helper availability change.

## Test and Build Signals

Build signals from this file include successful compilation with the default SMB2/SMB3 operation tables and with optional feature matrices: xattrs enabled/disabled, SMB Direct enabled/disabled, insecure legacy SMB2.0 enabled/disabled, debug/stats enabled/disabled, and DFS upcall enabled/disabled. The table initializers are dense, so missing helper declarations or mismatched operation signatures should surface at compile time.

Runtime test signals should cover dialect selection and mount negotiation for SMB2.1, SMB3.0/3.0.2, SMB3.1.1, and the SMB3-any/default dialect values. Negotiated read/write sizes should be checked with and without large MTU and, where available, SMB Direct and signing.

Credit tests should exercise concurrent reads/writes, reconnect while requests are in flight, echo/oplock credit reservation, `STATUS_PENDING` credit grants, large I/O credit reservation, and credit adjustment on short I/O. Useful observability comes from this file's tracepoints such as `trace_smb3_add_credits`, `trace_smb3_wait_credits`, `trace_smb3_adj_credits`, reconnect credit traces, and RW credit traces.

Compound operation tests should cover query info, directory enumeration, passthrough query/ioctl/set-info, EA set/query when configured, ACL get/set, and replayable error retry paths. Encrypted mounts should repeat those paths because compound padding and transform handling differ.

Filesystem behavior tests should cover copy range, duplicate extents on a refcounting-capable share, sparse file extension, punch hole, zero range with and without keep size, plain fallocate, collapse range, insert range, `SEEK_HOLE`, `SEEK_DATA`, and fiemap. These tests should verify both server-visible file contents and local cache/EOF consistency after the operation.

Encryption tests should include normal encrypted responses, large encrypted reads, offloaded decrypt when `server->min_offload` and in-flight conditions are met, malformed transform lengths, wrong session/key lookup behavior, and compounds after decryption. The expected signal is correct callback completion, MID state transitions, and no leaked folio queue buffers or SMB response buffers.

Network feature tests should cover `FSCTL_QUERY_NETWORK_INTERFACE_INFO` with empty, malformed, IPv4, IPv6, RDMA-capable, RSS-capable, and changed interface lists, plus channel interface update behavior. DFS referral, snapshot enumeration, change notify, reparse/SFU node creation, and network-name-deleted reconnect marking provide additional integration signals for less common operation table hooks.
