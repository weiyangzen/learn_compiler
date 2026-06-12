# Research: sources/linux/fs/smb/server/smb_common.c

## Purpose
Implements shared KSMBD protocol helpers: SMB dialect selection, SMB1 negotiate compatibility, SMB request validation, short 8.3 name generation, share-mode conflict checks, credential override/revert, and generic desired-access expansion.

## Important APIs/Data Structures
Key exported APIs include `ksmbd_verify_smb_message`, `ksmbd_smb_request`, `ksmbd_lookup_dialect_by_id`, `ksmbd_init_smb_server`, `ksmbd_smb_negotiate_common`, `ksmbd_smb_check_shared_mode`, `ksmbd_override_fsids`, `ksmbd_revert_fsids`, and `smb_map_generic_desired_access`. Local `struct smb_protocol` tables define supported SMB 2.1, 3.0, 3.02, and 3.1.1 dialect IDs and strings, with limited SMB1 negotiate handling.

## Control Flow
Incoming buffers are checked for RFC1002/SMB protocol signatures, then negotiation selects the highest client dialect allowed by `server_conf.min_protocol` and `server_conf.max_protocol`. SMB1 negotiate may upgrade to SMB2/3 handling when an SMB2 dialect is selected. Open conflict checks walk the inode file list under `m_lock` and compare desired access with prior share access.

## Dependencies
Depends on SMB protocol headers, connection/work/session/share management, VFS attribute helpers, `server_conf`, Linux credentials, group lists, and NLS conversion through `smbConvertToUTF16`.

## Integration Points
Used by connection setup, SMB2 negotiate handlers, directory enumeration, create/open paths, access checks, and VFS calls that need impersonated fsuid/fsgid credentials.

## Risks
Dialect parsing must stay bounds-checked because it reads client wire buffers. Share-mode logic is concurrency-sensitive and must preserve stream-vs-file distinctions. Credential override must always pair with `ksmbd_revert_fsids`.

## Test/Build Signals
Build coverage comes from `CONFIG_SMB_SERVER`. Runtime signals include negotiate success/failure, SMB1 negotiate upgrade behavior, share violation tests, 8.3 short-name directory listings, and forced UID/GID share tests.
