# Research: sources/linux/fs/smb/server/smbacl.c

## Purpose
Translates between SMB/NT security descriptors and Linux ownership, mode bits, POSIX ACLs, inherited ACLs, and stored Windows ACL xattrs.

## Important APIs/Data Structures
Exports `parse_sec_desc`, `build_sec_desc`, `init_acl_state`, `free_acl_state`, `posix_state_to_acl`, `compare_sids`, `smb_inherit_flags`, `smb_inherit_dacl`, `smb_check_perm_dacl`, `set_info_sec`, `id_to_sid`, and `ksmbd_init_domain`. It uses predefined SIDs for domain users, Unix users/groups, NFS UID/GID/mode SIDs, creator owner/group, everyone, and authenticated users.

## Control Flow
Parsing validates descriptor offsets and SID sizes, maps owner/group SIDs to idmapped kernel IDs, converts DACL ACEs into mode bits and optional POSIX ACL entries, then updates inode attributes. Building allocates owner/group SIDs, emits a self-relative descriptor, and either constructs a mode-derived DACL or merges an existing NT DACL with POSIX ACL-derived ACEs.

## Dependencies
Depends on Linux idmapped mount APIs, POSIX ACL APIs, KSMBD share config, SMB ACL protocol layouts, common access masks, VFS xattr helpers, and `server_conf.domain_sid`.

## Integration Points
Called by security-info SMB commands, file create inheritance, permission checks, and VFS xattr storage. `set_info_sec` updates POSIX ACLs and optionally stores NTACL metadata when the share enables ACL xattrs.

## Risks
This code is highly bounds-sensitive because it parses client-provided descriptors and stored xattrs. SID-to-ID mapping around idmapped mounts can change ownership unexpectedly if mishandled. Inheritance code must avoid ACE count and size overflows.

## Test/Build Signals
Important tests include owner/group security descriptor set/get, inherited ACEs on directories and files, POSIX ACL enabled/disabled builds, idmapped mount behavior, malformed descriptor rejection, and Windows ACL permission denial paths.
