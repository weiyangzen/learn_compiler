# Research: sources/linux/fs/smb/client/smb2proto.h

## Purpose
`smb2proto.h` is the SMB2/SMB3 client prototype surface. It declares the request builders, send helpers, parsers, crypto setup hooks, replay/reconnect helpers, query/set operations, and file/tree/session operations implemented across the SMB client SMB2 files.

## Important APIs/Data Structures
- Error and receive handling: `map_smb2_to_linux_error`, `smb2_init_maperror`, `smb2_check_message`, `smb2_calc_size`, `smb2_check_receive`, and the exported test map symbols.
- Transport/signing setup: `smb2_verify_signature`, `smb2_setup_request`, `smb2_setup_async_request`, `smb3_crypto_aead_allocate`, `smb_rqst_len`, and `smb3_encryption_required`.
- Path and response parsers: `cifs_convert_path_to_utf16`, `smb2_parse_native_symlink`, `smb2_parse_symlink_response`, `smb2_validate_iov`, `smb2_validate_and_copy_iov`, `posix_info_parse`, and `posix_info_sid_size`.
- Core operations: `SMB2_negotiate`, `SMB2_sess_setup`, `SMB2_logoff`, `SMB2_tcon`, `SMB2_tdis`, `SMB2_open`, `SMB2_close`, `SMB2_read`, `SMB2_write`, `SMB2_ioctl`, `SMB2_query_directory`, `SMB2_query_info`, `SMB2_set_info`, `SMB2_lock`, and filesystem query helpers.
- Init/free APIs expose compound-friendly request construction for open, ioctl, close, flush, query-info, query-directory, and set-info.
- Reconnect/replay APIs include `smb2_reconnect_server`, `smb2_set_next_command`, `smb2_set_related`, `smb2_set_replay`, `smb2_should_replay`, and cancelled close/mid handling.

## Control Flow
This header does not run logic, but it establishes call boundaries. Higher-level CIFS code and dialect operation tables call these declarations to perform SMB2 protocol work. Compound request paths can call `*_init`, adjust or chain requests, send them through common transport, then call matching `*_free` functions.

## Dependencies
- Forward declarations reference `struct smb_rqst`, `struct TCP_Server_Info`, `struct cifs_ses`, `struct cifs_tcon`, `struct cifs_io_parms`, `struct cifs_open_parms`, `struct cifs_io_subrequest`, `struct cifs_search_info`, `struct inode`, `struct dentry`, `struct kstatfs`, and SMB2 wire structures.
- It depends on CIFS security enums, Linux VFS types, and SMB2 common protocol structures included elsewhere in the build.

## Integration Points
- Implementations are distributed mainly across `smb2pdu.c`, `smb2transport.c`, encryption/error/parser files, and symlink/reparse handling files outside this work item.
- The declarations are consumed by operation tables that select behavior by negotiated dialect and by shared CIFS logic that is protocol-version agnostic.
- Request lifecycle rules encoded by prototype pairs are integration contracts: callers must free buffers with the matching `*_free` function.

## Risks
- Prototype drift between this header and implementation breaks operation-table wiring or causes subtle ABI mismatches inside the kernel build.
- Init/free functions expose ownership assumptions that are easy to misuse in compound operations.
- Many APIs accept raw offsets, lengths, and pointers into network buffers; callers must preserve validation semantics from the implementation.

## Test/Build Signals
- Full CIFS build is the primary signal for signature/prototype consistency.
- Compound operation tests should exercise init/free APIs directly through open/query/close chains.
- Static analysis should confirm every initialized `smb_rqst` has the right free path and that callers respect returned buffer ownership.
