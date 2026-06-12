# Research: sources/linux/fs/smb/client/cifsacl.c

## Purpose

`cifsacl.c` implements CIFS/SMB ACL translation for the client. It maps Windows security descriptors, SIDs, DACLs, and ACEs to Linux ownership and mode data, and builds updated security descriptors for chmod/chown-style operations. It also owns the `cifs.idmap` key type used for SID-to-uid/gid and uid/gid-to-SID upcalls, plus the legacy POSIX ACL get/set entry points when CIFS POSIX extensions are enabled.

## Important APIs/Data Structures

- Public functions exported through `cifsproto.h`: `init_cifs_idmap`, `exit_cifs_idmap`, `sid_to_id`, `cifs_acl_to_fattr`, `id_mode_to_cifs_acl`, `get_cifs_acl`, `get_cifs_acl_by_fid`, `set_cifs_acl`, `cifs_get_acl`, `cifs_set_acl`, `setup_authusers_ACE`, `setup_special_mode_ACE`, and `setup_special_user_owner_ACE`.
- `cifs_idmap_key_type` registers the `cifs.idmap` key type, with custom instantiate/destroy logic for small inline payloads versus allocated payloads.
- Well-known SID constants include `sid_everyone`, `sid_authusers`, Samba Unix SID forms `S-1-22-1/2`, and Microsoft/Apple NFS-style `S-1-5-88-1/2/3` SIDs for uid, gid, and mode.
- Security descriptor objects are `struct smb_ntsd`, `struct smb_acl`, `struct smb_ace`, and `struct smb_sid` from common SMB ACL definitions and `cifsacl.h`.
- Permission conversion helpers include `access_flags_to_mode`, `mode_to_access_flags`, `fill_ace_for_sid`, `populate_new_aces`, `set_chmod_dacl`, and `build_sec_desc`.

## Control Flow

- Module setup calls `init_cifs_idmap()`, which prepares root override credentials, allocates a private `.cifs_idmap` keyring, registers `cifs.idmap`, and stores credentials in `root_cred`. Module exit calls `exit_cifs_idmap()` to revoke the keyring and unregister the key type.
- SID-to-id conversion first validates subauthority count, optionally extracts uid/gid directly from Unix/NFS well-known SIDs when `idsfromsid` or SMB3 POSIX extensions apply, then falls back to a `request_key()` upcall using strings like `os:S-...` or `gs:S-...`. Failed mappings deliberately fall back to mount uid/gid and still return success.
- Id-to-SID conversion builds key descriptions like `oi:<uid>` or `gi:<gid>`, performs an upcall with root override credentials, validates returned SID length, and copies it into caller storage.
- `cifs_acl_to_fattr()` gets a security descriptor through dialect ops, by fid when available, then `parse_sec_desc()` maps owner/group SIDs and parses the DACL into `cifs_fattr` mode bits.
- `id_mode_to_cifs_acl()` fetches the current descriptor, estimates output descriptor size, calls `build_sec_desc()` to rewrite DACL or owner/group SIDs, then sends it with dialect `set_acl`.
- Legacy SMB1 helper paths open a file with `READ_CONTROL`, `WRITE_DAC`, `WRITE_OWNER`, or `SYSTEM_SECURITY`, call CIFS SMB1 ACL requests, and close the temporary fid.
- POSIX ACL VFS hooks are compiled only with `CONFIG_CIFS_ALLOW_INSECURE_LEGACY && CONFIG_CIFS_POSIX`; they build a full path and call `cifs_do_get_acl` or `cifs_do_set_acl`.

## Dependencies

- Includes Linux keyrings, credentials, POSIX ACL APIs, allocation, string, and filesystem headers.
- Depends on `cifsglob.h`, `cifsacl.h`, `cifsproto.h`, `cifs_debug.h`, `fs_context.h`, `cifs_fs_sb.h`, and `cifs_unicode.h`.
- Uses dialect operation hooks from `struct smb_version_operations` for get/set ACL dispatch.
- Uses SMB1-specific functions such as `CIFSSMBGetCIFSACL`, `CIFSSMBSetCIFSACL`, `CIFS_open`, and `CIFSSMBClose` only under `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`.

## Integration Points

- Called from inode/stat population paths through `cifs_acl_to_fattr()` to derive Linux uid/gid/mode from server ACLs.
- Called from setattr/chmod/chown paths through `id_mode_to_cifs_acl()` to push owner, group, or DACL updates back to the server.
- Provides the VFS `.get_acl` and `.set_acl` functions referenced by inode operation tables in `cifsfs.c`.
- Shares ACL constants and wire structs with `cifsacl.h` and common SMB ACL headers.
- Relies on userspace key helpers for idmapping, so mount behavior depends on keyring configuration and helper availability.

## Risks

- Descriptor parsing is pointer-offset heavy; malformed server responses can cause out-of-bounds reads if validation regresses. `validate_dacl`, `parse_sid`, and `dacl_offset_valid` are key defensive points.
- SID comparison returns zero once shared prefixes match and does not require equal subauthority counts after comparing the minimum count; this behavior is relied on in local matching and should be reviewed carefully before changing.
- `id_mode_to_cifs_acl()` allocates an estimated output size based on ACE counts and `sizeof(struct smb_ace)`; underestimation would be memory-corrupting, so sizing logic and ACE size calculation must stay aligned.
- Fallback from failed SID mapping to mount uid/gid hides idmapping failures by design, which can surprise callers expecting strict identity preservation.
- Legacy POSIX ACL hooks depend on old CIFS dialect features and are conditionally unavailable.

## Test/Build Signals

- Core ACL translation code is part of the CIFS client build that includes this source file.
- Some get/set server ACL helpers are compiled only when `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` is defined in this source.
- VFS POSIX ACL hooks return `-EOPNOTSUPP` unless both `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` and `CONFIG_CIFS_POSIX` are enabled.
- Useful runtime signals are `cifs_dbg()` ACL/idmap messages, `trace_smb3_eio()` for malformed descriptors/keys, chmod/chown behavior on `cifsacl`, `modefromsid`, and `idsfromsid` mounts, and xfstests-style ACL/chown/chmod coverage against Samba/Windows/ksmbd.
