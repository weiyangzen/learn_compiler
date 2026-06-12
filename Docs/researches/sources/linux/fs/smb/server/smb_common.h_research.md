# Research: sources/linux/fs/smb/server/smb_common.h

## Purpose
Defines shared KSMBD protocol constants, wire structures, access-mask macros, version operation hooks, and common helper prototypes used by SMB command processing.

## Important APIs/Data Structures
Protocol constants range from `SMB1_PROT` through `SMB311_PROT`, with `BAD_PROT` for invalid selection. Access macros map Windows generic rights to concrete file rights. Important structs include `smb_negotiate_rsp`, `fs_extended_info`, `object_id_info`, directory info response layouts, `smb_version_ops`, and `smb_version_cmds`. `smb_get_msg` returns the SMB body after the four-byte RFC1002 header.

## Control Flow
This header provides callback contracts for protocol-specific operations: command extraction, response header initialization, session/tree validation, signing, encryption, transform detection, and response buffer allocation. Runtime code installs an ops table per negotiated dialect and dispatches through these hooks.

## Dependencies
Includes Linux kernel basics, KSMBD globals, common SMB1/SMB2/FSCC protocol definitions, and local SMB2 PDU definitions. It forward-declares KSMBD VFS/stat types to avoid pulling in full VFS definitions.

## Integration Points
Included by negotiate, SMB2 command, transport, VFS, and ACL layers. The function prototypes in this header bridge connection setup, directory enumeration, share-mode checks, and credential override logic.

## Risks
The access-right constants must match SMB protocol expectations; drift can break client authorization semantics. The packed wire structures must remain layout-compatible with protocol responses. `smb_get_msg` assumes callers have validated a minimum buffer length.

## Test/Build Signals
Compile failures in most server files reveal signature or structure drift. Runtime protocol tests should cover negotiate, signing/encryption dispatch, directory query layouts, and generic access-mask mapping.
