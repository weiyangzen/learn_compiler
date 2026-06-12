# Research: sources/linux/fs/smb/server/smb2pdu.h

## Purpose

`smb2pdu.h` defines the SMB2/SMB3 PDU-facing constants, packed wire helper structures, information-class size constants, POSIX extension metadata, session state flags, and function prototypes used by the ksmbd SMB2 command implementation. It is the public local interface for `smb2pdu.c` and for other SMB server code that needs to initialize SMB2/SMB3 dialect behavior, validate or emit SMB2 packets, route command handlers, and apply signing/encryption/preauth processing.

The header is not a full definition of every SMB2 wire structure; many request/response structs come from included headers. Its role is to collect ksmbd-specific SMB2 PDU declarations and small wire fragments that `smb2pdu.c` consumes directly.

## Important APIs and Data Structures

Global protocol and sizing constants include create action flags (`FILE_SUPERSEDED`, `FILE_OPENED`, `FILE_CREATED`, `FILE_OVERWRITTEN`), `SMB2_MAX_CREDITS`, `MAX_SMB2_HDR_SIZE`, SMB 2.1 and SMB3 default/min/max transfer sizes, SMB3 max message size, SMB2 session states, `SMB2_SESSION_TIMEOUT`, Apple create context tag `SMB2_CREATE_AAPL`, and `DURABLE_HANDLE_MAX_TIMEOUT`.

SMB 3.1.1 negotiation support centers on `struct preauth_integrity_info`, which stores the negotiated preauth hash id and hash value. `OFFSET_OF_NEG_CONTEXT` is selected differently when Kerberos support changes the negotiate response security buffer length and padding.

Create-context and ioctl helper structs include `create_alloc_size_req`, `create_durable_rsp`, `create_posix_rsp`, `sockaddr_storage_rsp`, `file_object_buf_type1_ioctl_rsp`, and `file_sparse`. These are packed to match SMB wire layout and are used by create response/request context handling and FSCTL handlers.

File and filesystem information constants define output sizes or class identifiers used by query/set info handling. Examples include `FILE_BASIC_INFORMATION_SIZE`, `FILE_STANDARD_INFORMATION_SIZE`, `FILE_ALL_INFORMATION_SIZE`, `FILE_NETWORK_OPEN_INFORMATION_SIZE`, `FS_ATTRIBUTE_INFORMATION_SIZE`, `FS_FULL_SIZE_INFORMATION_SIZE`, and `FS_POSIX_INFORMATION_SIZE`. `struct fs_type_info` maps filesystem names to magic numbers.

The header defines packed file-info payload structs used by query/set info paths: `smb2_file_access_info`, `smb2_file_alignment_info`, `smb2_file_alt_name_info`, `smb2_file_stream_info`, `smb2_file_standard_info`, `smb2_file_ea_info`, `smb2_file_alloc_info`, `smb2_file_disposition_info`, `smb2_file_pos_info`, `smb2_file_mode_info`, `smb2_file_comp_info`, `smb2_file_attr_tag_info`, `smb2_ea_info_req`, `smb2_ea_info`, `create_ea_buf_req`, `create_sd_buf_req`, and `smb2_posix_info`.

The exported function prototypes are grouped into server dialect initialization, tunable transfer/credit limits, response/header helpers, session/tree validation, signing/encryption/preauth helpers, async interim response helpers, message validation, and SMB2 command handlers. The command handler prototypes mirror the major SMB2 command set implemented in `smb2pdu.c`.

POSIX extension constants define SMB POSIX file-type values and the bit shift used to encode file type into POSIX mode fields.

## Control Flow

The header shapes control flow by declaring the functions that the SMB server dispatch path can call. A typical request flow starts with message checking, response buffer allocation, SMB2 response header initialization, session/tree validation, command handler invocation, optional chained-command handling, credit update, signing/preauth/encryption processing, and transport send.

Dialect control flow is represented by `init_smb2_1_server`, `init_smb3_0_server`, `init_smb3_02_server`, and `init_smb3_11_server`, plus tunables for max read, write, transaction, and credits. Negotiate and session setup use `init_smb2_neg_rsp`, `smb2_handle_negotiate`, `smb2_sess_setup`, `smb3_preauth_hash_rsp`, and `smb3_11_final_sess_setup_resp`.

Authentication and state validation flow through `smb2_check_user_session`, `smb2_get_ksmbd_tcon`, and `lookup_chann_list`. Command handlers then use the packed data structures and info-class constants to encode the relevant response body.

Signing and encryption flow is separated into SMB2 signing, SMB3 signing, and SMB3 transform encryption/decryption prototypes. This lets the wider server pipeline choose the correct operation based on dialect, command, session, and packet state.

## Dependencies

The header directly includes `ntlmssp.h` and `smbacl.h`, which supply authentication/security descriptor types needed by declarations such as create security descriptor buffers and prototypes that operate on SMB security metadata. It also relies on many types declared elsewhere in the ksmbd codebase, including `struct ksmbd_conn`, `struct ksmbd_work`, `struct ksmbd_session`, `struct channel`, `struct file_lock`, and several SMB2 wire structs included transitively by the compilation unit.

Within this work item, the important dependency is from `smb2pdu.c` to this header's constants, packed helper structs, POSIX constants, and exported prototypes. The header intentionally keeps wire structs packed because these objects are overlaid on network request/response buffers.

## Integration Points

The header is an integration contract between the SMB2 command implementation and the rest of the SMB server. Other code can call the exported helpers to identify SMB2 negotiate packets, identify SMB2 responses, get commands, allocate/init responses, validate sessions and tree connects, handle compound packets, manage credits, and invoke individual command handlers.

It integrates with the authentication layer through NTLMSSP-related includes and session setup prototypes. It integrates with ACL/security code through security descriptor create contexts, query/set security info paths, and `smbacl.h` types.

It integrates with the transport/security layer through signing and encryption prototypes. SMB2/SMB3 signing helpers operate over work/session state, while SMB3 transform helpers detect, decrypt, and encrypt transform packets.

It integrates with filesystem behavior through the file-info and filesystem-info structures/constants that query and set handlers use to encode VFS metadata into SMB wire format. The POSIX extension structs and constants are an explicit bridge between Linux inode metadata and SMB3 POSIX responses.

## Risks

Because this header defines packed wire layouts, field order, field width, endian annotations, and flexible-array positions are compatibility-sensitive. Any structure change can alter network-visible ABI and break clients or cause incorrect buffer parsing.

The size constants are also risky. Some constants represent SMB information classes, while others represent response payload sizes. Confusing class ids with byte sizes or changing these values without matching implementation changes can produce malformed query info responses.

Compile-configuration risk exists around `OFFSET_OF_NEG_CONTEXT`, which changes when Kerberos is enabled. The negotiate response layout in `smb2pdu.c` depends on this value matching the actual GSS buffer and padding layout.

The prototypes expose many functions that rely on partially initialized `ksmbd_work`, connection, session, tree, and response iovec state. Callers must preserve the expected ordering, especially for compound commands, signing/encryption, credits, and error response construction.

The POSIX extension structures and constants encode Linux-specific metadata in SMB wire format. Incorrect SID buffer sizing, mode file-type bits, or name length handling can create interoperability or security descriptor interpretation issues.

## Test/Build Signals

Build coverage should include configurations with and without Kerberos so `OFFSET_OF_NEG_CONTEXT` and session setup declarations remain consistent. SMB server builds should compile all prototypes against their implementations in `smb2pdu.c`, catching signature drift.

Wire-layout tests or protocol interoperability tests should cover create contexts, durable responses, POSIX create/query responses, EA buffers, file stream info, file standard/basic/all info, compression info, attribute tag info, filesystem info classes, FSCTL sparse/object/network-interface responses, and SMB3 transform/signing paths.

Good runtime signals are successful SMB2/SMB3 negotiation, correct session state transitions, valid query/set info responses for each supported info class, correct POSIX extension responses only when negotiated, and stable behavior under compound requests and encrypted/signed sessions.
