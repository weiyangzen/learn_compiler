# Research: sources/linux/fs/smb/client/cifssmb.c

## Purpose

`cifssmb.c` is the SMB1/CIFS PDU construction and response-decoding layer for the Linux CIFS client. It builds legacy SMB_COM requests for negotiation, tree connect/disconnect, session logoff, path operations, open/close, synchronous and asynchronous file I/O, byte-range locks, POSIX extensions, NT transaction IOCTLs, DFS referrals, filesystem queries, metadata setters, ACLs, and extended attributes.

The file is mostly protocol glue: callers pass VFS/CIFS client state such as `struct cifs_tcon`, `struct cifs_ses`, `struct cifs_open_parms`, `struct cifs_io_parms`, `struct cifs_io_subrequest`, pathname strings, handles, and output buffers; this code allocates a CIFS request buffer, assembles SMB1 wire fields with little-endian conversion, sends it through the CIFS transport helpers, validates response sizes/offsets, and copies decoded data back into kernel-side structures.

## Important APIs and Data Structures

- Request initializers: `small_smb_init()`, `small_smb_init_no_tc()`, `__smb_init()`, `smb_init()`, `smb_init_no_reconnect()`, and `smb_init_nttransact()` centralize buffer allocation, `header_assemble()`, reconnect gating, MID assignment in no-tree contexts, and stats increments.
- Reconnect and session APIs: `cifs_reconnect_tcon()`, `CIFSSMBNegotiate()`, `CIFSTCon()`, `CIFSSMBTDis()`, `CIFSSMBEcho()`, and `CIFSSMBLogoff()` manage SMB1 negotiation, tree/session lifecycle, echo liveness, signing/security mode setup, server capabilities, and Unix capability reset.
- File and directory APIs: `CIFSSMBDelFile()`, `CIFSPOSIXDelFile()`, `CIFSSMBRmDir()`, `CIFSSMBMkDir()`, `CIFSPOSIXCreate()`, `SMBLegacyOpen()`, `CIFS_open()`, `CIFSSMBClose()`, `CIFSSMBFlush()`, rename/link/symlink helpers, and reparse point helpers build path or handle based SMB1/TRANSACTION2/NT_TRANSACT calls.
- I/O APIs: `cifs_async_readv()`, `CIFSSMBRead()`, `CIFSSMBWrite()`, `cifs_async_writev()`, and `CIFSSMBWrite2()` issue READ_ANDX/WRITE_ANDX requests. The async paths use `struct smb_rqst`, `struct kvec`, `struct iov_iter`, `struct cifs_io_subrequest`, MID callbacks, credits, and netfs completion helpers.
- Locking APIs: `cifs_lockv()`, `CIFSSMBLock()`, and `CIFSSMBPosixLock()` encode Windows and POSIX byte-range locks, including oplock break release and blocking/nonblocking behavior.
- Metadata and query APIs: `SMBQueryInformation()`, `CIFSSMBQFileInfo()`, `CIFSSMBQPathInfo()`, `CIFSSMBUnixQFileInfo()`, `CIFSSMBUnixQPathInfo()`, `CIFSFindFirst()`, `CIFSFindNext()`, `CIFSFindClose()`, `CIFSGetSrvInodeNumber()`, `CIFSGetDFSRefer()`, `SMBOldQFSInfo()`, `CIFSSMBQFSInfo()`, `CIFSSMBQFSAttributeInfo()`, `CIFSSMBQFSDeviceInfo()`, `CIFSSMBQFSUnixInfo()`, `CIFSSMBSetFSUnixInfo()`, and `CIFSSMBQFSPosixInfo()` populate `FILE_*`, `FILE_SYSTEM_*`, `struct kstatfs`, search state, inode number, DFS referral, and tcon capability structures.
- Setters and ACL/EA APIs: `CIFSSMBSetEOF()`, `CIFSSMBSetFileSize()`, `SMBSetInformation()`, `CIFSSMBSetFileInfo()`, `CIFSSMBSetFileDisposition()`, `CIFSSMBSetPathInfo()`, `CIFSSMBUnixSetFileInfo()`, `CIFSSMBUnixSetPathInfo()`, `CIFSSMBGetCIFSACL()`, `CIFSSMBSetCIFSACL()`, `cifs_do_get_acl()`, `cifs_do_set_acl()`, `CIFSSMBQAllEAs()`, and `CIFSSMBSetEA()` convert kernel metadata into SMB1 transaction payloads.
- Local validators and converters include `validate_t2()`, `validate_ntransact()`, `decode_ext_sec_blob()`, `convert_disposition()`, `access_flags_to_smbopen_mode()`, POSIX ACL conversion helpers, and `cifs_fill_unix_set_info()`.

## Control Flow

Most exported operations follow the same request lifecycle. They call `smb_init()` or `small_smb_init()` to check reconnect state and allocate a large or small CIFS buffer; fill fixed SMB words, setup words, parameter blocks, data blocks, `ByteCount`, offsets, and endian-converted values; send via `SendReceive()`, `SendReceive2()`, `SendReceiveNoRsp()`, or `cifs_call_async()`; validate transaction response layout where needed; copy decoded data into caller-owned outputs; release request/response buffers; and retry on `-EAGAIN` only for operations where the caller does not need to rebuild a stale server handle.

`cifs_reconnect_tcon()` is the main front door before most requests. It refuses most commands during `TID_EXITING`, waits for reconnect, negotiates protocol/session if channels require it, tree-connects again if needed, invalidates open files on tree reconnect, resets Unix caps, and returns `-EAGAIN` for handle-based operations that cannot safely continue with stale FIDs.

Negotiation and tree connect have specialized setup. `CIFSSMBNegotiate()` sends dialect strings, handles extended-security selection, records server capability limits and cryptographic negotiation flavor, decodes the extended security blob when present, and enables signing. `CIFSTCon()` manually builds TREE_CONNECT_ANDX because no tcon exists yet, copies the server native filesystem string, identifies IPC shares, records optional support flags, and handles Unix-capability reset during reconnect.

Async read/write flows hand ownership to MID callbacks. `cifs_async_readv()` and `cifs_async_writev()` build one-header `struct smb_rqst` requests and submit through `cifs_call_async()`. `cifs_readv_callback()` verifies signatures when required, accounts bytes, sets netfs subrequest flags for progress/retry/EOF, releases credits, terminates the netfs read subrequest, and releases the MID. `cifs_writev_callback()` checks the response, derives the written byte count, handles short write as `-ENOSPC`, terminates the write subrequest, and returns credits.

TRANSACTION2 and NT_TRANSACT operations rely on offset/count validation before dereferencing response payloads. `validate_t2()` checks word count, parameter/data offsets, combined sizes, and negotiated buffer bounds. `validate_ntransact()` computes end-of-SMB from ByteCount and rejects parameter/data pointers or counts outside the response buffer. Individual query/set functions then check minimum ByteCount or expected payload sizes before copying.

## Dependencies

This file depends on Linux kernel facilities for VFS types, file locking, page/cache/netfs I/O, allocation, endian and unaligned helpers, task I/O accounting, POSIX ACLs, and tracing. It includes CIFS client headers for global state, protocol declarations, SMB1 structures, ACL handling, Unicode/path conversion, debug output, fscache, SMB Direct, DFS upcall support, and common FSCTL definitions.

Transport and session behavior is delegated to shared CIFS helpers such as `SendReceive*()`, `cifs_call_async()`, `cifs_wait_for_server_reconnect()`, `cifs_negotiate_protocol()`, `cifs_setup_session()`, `cifs_tree_connect()`, `header_assemble()`, `get_next_mid()`, `cifs_check_receive()`, `cifs_verify_signature()`, `add_credits()`, `release_mid()`, and response buffer release helpers. Path conversion uses `cifsConvertToUTF16()`, `cifs_strndup_from_utf16()`, `copy_path_name()`, `cifs_remap()`, and NLS tables.

Conditional code depends on `CONFIG_CIFS_POSIX`, `CONFIG_FS_POSIX_ACL`, `CONFIG_CIFS_XATTR`, and `CONFIG_CIFS_DFS_UPCALL`. Runtime behavior depends on negotiated SMB1 capability flags such as `CAP_UNICODE`, `CAP_STATUS32`, `CAP_DFS`, `CAP_EXTENDED_SECURITY`, `CAP_LARGE_FILES`, `CAP_LARGE_WRITE_X`, `CAP_UNIX`, and `CAP_INFOLEVEL_PASSTHRU`.

## Integration Points

The file is integrated upward with the CIFS VFS operation layer: lookup, create, unlink, mkdir/rmdir, open, close, read, write, lock, setattr, statfs, xattr, ACL, symlink, hardlink, DFS, and reparse point operations call these routines to perform SMB1 protocol work. It also integrates with netfs for asynchronous read/write completion and with CIFS stats/tracing for accounting and diagnostics.

It sits beside SMB2/SMB3 implementations but remains the SMB1 transport/PDU backend. The call pattern is sensitive to the difference between path-based commands, which can often retry after reconnect, and handle-based commands, where the caller must reopen or rebuild state if the server-side FID is stale.

The reparse point creation path bridges SMB1 NT_TRANSACT FSCTLs with higher-level inode creation: it creates an object, optionally sets EAs under `CONFIG_CIFS_XATTR`, sends `FSCTL_SET_REPARSE_POINT`, queries the new inode, closes the handle, and deletes the intermediate object if setup fails.

## Risks

The highest-risk areas are wire-buffer bounds, offset arithmetic, and retry semantics. Many functions manually compute `params`, `byte_count`, `DataOffset`, `ParameterOffset`, Unicode padding, and variable-length path/name/EA payloads; a bad size calculation can corrupt requests or allow malformed server responses to be dereferenced. The validators cover common TRANSACTION2/NT_TRANSACT cases, but several comments mark missing or incomplete validity checks.

Reconnect handling is subtle. Path operations retry on `-EAGAIN`, but handle-based operations often cannot because the FID may be invalid after reconnect. Mistakenly retrying a handle operation locally could operate on a stale or wrong server handle; failing to retry path operations can produce spurious user-visible failures.

Legacy server compatibility drives many branches and workarounds, including old read/write formats, OS/2 CountHigh masking, Win9x query/set info behavior, Unix extensions, CAP_INFOLEVEL_PASSTHRU alternatives, and fallback from path info set to open-handle set. Changes need testing across old SMB1 servers and Samba variants, not just the modern happy path.

Security-sensitive parsing includes negotiate security blobs, DFS referrals, NT security descriptors, POSIX ACLs, EAs, and reparse buffers. All response-derived lengths, offsets, and counts must remain checked before copying, especially where returned ByteCount and data count disagree.

## Test and Build Signals

Compile coverage requires building the CIFS client with SMB1 support and relevant options: `CONFIG_CIFS`, plus combinations of `CONFIG_CIFS_POSIX`, `CONFIG_FS_POSIX_ACL`, `CONFIG_CIFS_XATTR`, and `CONFIG_CIFS_DFS_UPCALL`. Warnings in this file are meaningful because many structures are protocol-packed and rely on exact offset calculations.

Runtime signals include CIFS debug messages, tracepoints such as `trace_smb3_read_*`, `trace_smb3_rw_credits`, and netfs subrequest traces, plus `smb_EIO*` trace codes for malformed responses. Useful behavioral tests mount SMB1-capable Samba/Windows-compatible shares and exercise negotiate/tree reconnect, path create/delete/rename, large and old-style read/write offsets, async I/O, locks, DFS referral lookup, statfs, Unix extension queries, ACLs, EAs, and reparse-point create/query failure cleanup.

Regression tests should specifically include malformed or boundary-sized server responses for TRANSACTION2 and NT_TRANSACT parsing, Unicode and non-Unicode path encoding, path lengths near `PATH_MAX`, EA name/value limits, reconnect during open/read/write/close/search, and server responses with short ByteCount or inconsistent data offsets.
