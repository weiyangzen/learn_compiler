# Research: sources/linux/fs/smb/server/smb2pdu.c

## Purpose

`smb2pdu.c` is the main SMB2/SMB3 protocol command implementation for the ksmbd server. It receives parsed `ksmbd_work` items containing SMB2 request buffers, initializes response buffers, validates session/tree/file state, dispatches each SMB2 command handler, encodes wire responses, and maps Linux/VFS/authentication failures into NT status codes.

The file covers both connection/session control and the data path: negotiation, session setup, tree connect/disconnect, create/open, query directory, query/set info, close, echo, read, write, flush, cancel, byte-range locks, ioctl/FSCTL operations, oplock/lease break acknowledgements, signing, preauthentication hashing, and SMB3 encryption/decryption. It also contains local helper logic for compound requests, credits, async interim responses, DOS attributes, create contexts, extended attributes, alternate data streams, durable handles, RDMA transfer descriptors, and directory enumeration response layout.

## Important APIs and Data Structures

The exported command handlers are the primary API surface declared in `smb2pdu.h`: `smb2_handle_negotiate`, `smb2_sess_setup`, `smb2_tree_connect`, `smb2_tree_disconnect`, `smb2_session_logoff`, `smb2_open`, `smb2_query_dir`, `smb2_query_info`, `smb2_close`, `smb2_echo`, `smb2_set_info`, `smb2_read`, `smb2_write`, `smb2_flush`, `smb2_cancel`, `smb2_lock`, `smb2_ioctl`, `smb2_oplock_break`, and `smb2_notify`.

The shared transport/protocol helpers include `init_smb2_rsp_hdr`, `smb2_allocate_rsp_buf`, `is_chained_smb2_message`, `smb2_set_rsp_credits`, `smb2_set_err_rsp`, `set_smb2_rsp_status`, `smb2_check_user_session`, and `smb2_get_ksmbd_tcon`. These functions manage SMB2 headers, response iovecs, RFC1001 lengths, compound command offsets, session lookup, tree lookup, and credit accounting.

Security and crypto APIs include `smb2_is_sign_req`, `smb2_check_sign_req`, `smb2_set_sign_rsp`, `smb3_check_sign_req`, `smb3_set_sign_rsp`, `smb3_preauth_hash_rsp`, `smb3_encryption_negotiated`, `smb3_is_transform_hdr`, `smb3_decrypt_req`, `smb3_encrypt_resp`, and `smb3_11_final_sess_setup_resp`. These operate over SMB2 headers, session keys, per-channel SMB3 signing keys, SMB3 transform headers, and preauth hash state.

Key local structures include `smb2_query_dir_private`, which binds directory enumeration callbacks to a work item, search pattern, directory file, output cursor, and info level; `durable_info`, which tracks durable handle reconnect/request context state while processing create/open; and `preauth_integrity_info`, defined in the header and used through connection/session preauthentication hash storage. `WORK_BUFFERS()` is a central macro that selects current request/response pointers for normal versus compound SMB2 commands.

Most command handlers encode and decode typed SMB2 wire structs such as `smb2_negotiate_req/rsp`, `smb2_sess_setup_req/rsp`, `smb2_create_req/rsp`, `smb2_query_directory_req/rsp`, `smb2_query_info_req/rsp`, `smb2_read_req/rsp`, `smb2_write_req/rsp`, `smb2_ioctl_req/rsp`, and related file information structures supplied by included headers.

## Control Flow

The per-request flow begins with response allocation and header initialization. `smb2_allocate_rsp_buf()` chooses a small or large response buffer based on command type, query info class, and compound request status. `init_smb2_rsp_hdr()` mirrors request header fields into a server-to-client response header. For compound requests, `is_chained_smb2_message()` validates `NextCommand`, aligns previous responses, advances request/response offsets, and preserves compound file/session identifiers for related operations.

Negotiation starts in `smb2_handle_negotiate()`. It validates dialect and negotiate-context bounds, records client capabilities and GUID, selects SMB 2.1/3.0/3.0.2/3.1.1 server values, decodes SMB 3.1.1 preauth/encryption/compression/POSIX/signing contexts, builds response contexts, configures signing requirements, and moves the connection into setup-needed state. `init_smb2_neg_rsp()` handles the special SMB1-to-SMB2 auto-negotiation response form.

Session setup flows through `smb2_sess_setup()`. It creates or looks up a session, handles SMB3 multichannel binding checks, parses SPNEGO/NTLMSSP or Kerberos tokens, generates preauth hashes for SMB 3.1.1, authenticates the user, creates signing/encryption keys, updates session state, and pins either an authentication challenge/response or an error. Failed setup maps errors to status values and can delay repeated failed attempts.

Tree and session lifecycle commands are handled by `smb2_tree_connect()`, `smb2_tree_disconnect()`, and `smb2_session_logoff()`. Tree connect decodes the UNC path, extracts the share name, creates a tree connection, sets share type, maximal access, POSIX extension state, and share capabilities. Disconnect/logoff close associated file descriptors and transition tree/session states.

The create/open path in `smb2_open()` is the largest control flow. It validates compound flags, diverts IPC pipe creates, decodes POSIX and durable/lease contexts, converts the UTF-16 name, validates streams and veto names, checks impersonation/disposition/access/attributes, resolves or creates the path, checks share writability and security, opens the VFS file, creates ksmbd file identifiers, initializes ACLs/xattrs, manages alternate streams, links the file into inode state, grants oplocks/leases, handles delete-on-close and truncation/allocation size, updates DOS attributes, records durable state, and emits create response contexts for leases, maximal access, disk id, durable handles, and POSIX data.

Query paths split by information type. `smb2_query_dir()` validates the directory handle and information level, reserves dot entries, reads matching directory entries through `iterate_dir`, and encodes supported directory info classes. `smb2_query_info()` dispatches to file, filesystem, or security info helpers and then applies output-buffer checks. File info helpers gather VFS stat data, stream metadata, EA data, position/mode/compression, POSIX info, and security descriptors.

Set paths are routed by `smb2_set_info()`. File classes update basic attributes/times, allocation size, EOF, rename, link, delete disposition, EAs, current position, and mode. Security info delegates to `set_info_sec()`. Read/write paths validate file identifiers, access rights, sizes, offsets, optional RDMA descriptors, and then use VFS read/write or RPC pipe helpers before pinning payload iovecs.

Concurrency-sensitive flows include `smb2_lock()`, `smb2_cancel()`, and oplock/lease acknowledgement handlers. Locks build Linux `file_lock` objects, validate multi-lock ordering and conflicts, optionally enter async wait with interim `STATUS_PENDING`, support cancellation, and roll back partial lock acquisition on failure. Oplock/lease break acknowledgements validate requested state transitions, update oplock state, wake waiters, and return acknowledgement payloads.

The final response path can add credits, signing, preauth response hash updates, and SMB3 encryption. SMB3 encryption wraps response iovecs in a transform header and uses `ksmbd_crypt_message()`. Decryption validates transform sizes and session id, decrypts into the request buffer, and restores normal RFC1001 framing.

## Dependencies

The file depends on Linux kernel headers for crypto comparison, networking interfaces, syscalls, pathname/VFS operations, statfs, ethtool, fallocate, mounts, and file locks. It also depends on many ksmbd sibling headers for protocol constants, status codes, authentication, ASN.1/SPNEGO handling, connection/session/tree management, IPC and RDMA transports, VFS wrappers, ACL/security descriptor conversion, oplocks/leases, server configuration, request work state, ID allocation, NDR/RPC support, statistics, and TCP transport.

Within the allowed files, `smb2pdu.c` directly consumes constants, structures, and prototypes from `smb2pdu.h`, including response-size constants, create context wrappers, file info structs, POSIX type constants, session state values, and the exported function declarations. The implementation also assumes many wire structs and helper macros are provided by the included non-listed headers.

## Integration Points

The file integrates with the ksmbd request engine through `struct ksmbd_work`, `request_buf`, `response_buf`, response iovecs, `send_no_response`, async request lists, and compound request offsets. The dispatcher elsewhere can call the exported handlers after message validation and then apply signing, encryption, credit accounting, and transport writeback.

It integrates with connection/session state through `ksmbd_conn`, `ksmbd_session`, per-connection dialect/capability fields, preauth info, signing/encryption operations, session registration/lookup, multichannel channel lookup, and connection state transitions such as need-negotiate, need-setup, good, and reconnect.

Tree/share integration is through `ksmbd_tree_connect`, share config flags, path roots, writable state, IPC pipe shares, POSIX extension enablement, durable-handle availability, continuous availability, streams, ACL xattrs, DOS attribute storage, veto file names, and share fake filesystem capabilities.

VFS integration is extensive: path lookup, create, mkdir, dentry open, getattr/statfs, read/write, fallocate, truncate, fsync, rename, link, xattrs, security descriptors, POSIX ACL inheritance, byte-range locks, sparse/zero-data operations, clone/copy ranges, and directory iteration.

Protocol integration points include SMB2/SMB3 negotiate contexts, SPNEGO/NTLMSSP/Kerberos authentication tokens, SMB3 preauthentication integrity, SMB3 encryption transform headers, SMB2 signing/HMAC and SMB3 signing/CMAC, RDMA channel descriptors, FSCTL ioctls, oplock/lease state machines, and Windows-compatible NT status translation.

## Risks

Buffer bounds and offset validation are the dominant risk. The code parses many client-supplied offsets, lengths, counts, create contexts, query info classes, EA records, RDMA descriptors, copy chunks, and compound `NextCommand` values. Several helpers explicitly check minimum offsets and output limits, but any missed check could cause malformed response layout, out-of-bounds access, or inconsistent NT status reporting.

State-machine correctness is another major risk. Negotiation, session setup, multichannel binding, preauth hashes, durable reconnects, tree state, compound related operations, async lock cancellation, oplock/lease transitions, and encryption/signing key selection all depend on precise ordering and shared mutable state.

Permission and identity handling are sensitive. The open, query, set, read, write, rename, link, delete, EA, and security descriptor paths combine SMB desired access, share writability, DACL checks, Linux inode permissions, overridden filesystem ids, and special cases such as attribute-only opens or delete-on-close. Regressions can produce either access bypasses or client-visible incompatibilities.

Resource lifetime risk is high because the file manages path references, file references, durable references, `ksmbd_fd_put()`, xattr buffers, allocated payload buffers, lock objects, async argv, preauth/session objects, and response iovec ownership. Error paths are long, especially in `smb2_open()`, `smb2_query_info()`, `smb2_read()`, `smb2_lock()`, and `smb2_ioctl()`.

Compatibility risk is also high. Many behaviors are explicitly tuned to Windows clients, smbtorture behavior, SMB dialect differences, Apple AAPL behavior, POSIX extensions, and unsupported/dummy FSCTLs. Small changes to structure sizes, offsets, flags, file attributes, or status mappings can break clients even if Linux-side behavior still works.

## Test/Build Signals

Useful build signals are compiler coverage of this file with SMB server enabled, with and without `CONFIG_SMB_SERVER_KERBEROS5`, and configurations that exercise SMB2.1, SMB3.0, SMB3.0.2, SMB3.1.1, RDMA, POSIX ACLs, and xattr-backed ACL/DOS attributes.

Protocol tests should cover SMB2/SMB3 negotiate dialects and contexts, NTLMSSP and Kerberos session setup, failed authentication delay/status behavior, signing-required and encryption-required sessions, multichannel binding, preauth hash updates, and transform-header encryption/decryption.

Filesystem behavior tests should cover create/open dispositions, directory versus file creation, streams, POSIX create/query, maximal access, allocation-size context, durable handle reconnect, lease/oplock grants and breaks, delete-on-close, truncate, query dir paging, query/set file info classes, query security descriptors, EA get/set, rename/link, read/write including EOF and mincount, flush, locks including async cancel, and supported FSCTL ioctls.

Regression signals are correct NT status mappings, no leaked references or buffers on error paths, no response buffer overrun under small output sizes, correct compound response alignment and FID reuse, stable credit accounting, and interoperability with smbtorture-style SMB2/SMB3 command sequences.
