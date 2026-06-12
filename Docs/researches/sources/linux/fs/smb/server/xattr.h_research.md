# Research: sources/linux/fs/smb/server/xattr.h

## Purpose
Defines Samba-compatible xattr metadata formats used by KSMBD to preserve Windows filesystem semantics on POSIX filesystems.

## Important APIs/Data Structures
`struct xattr_dos_attrib` stores DOS attributes, EA size, size/allocation size, create/change/initial times, and validity flags. `struct xattr_smb_acl` and `struct xattr_acl_entry` describe POSIX ACL state for hashing. `struct xattr_ntacl` stores versioned NT security descriptor data, descriptor metadata, timestamps, and SHA-256 hashes for both the NTACL and POSIX ACL state.

## Control Flow
No executable flow exists here. VFS xattr code encodes/decodes these structs with NDR, hashes descriptor and ACL payloads, then stores them under fixed xattr names.

## Dependencies
Uses Linux xattr namespace prefixes through including contexts and fixed-size integer types. The structures are consumed by `vfs.c` and NDR helpers.

## Integration Points
`XATTR_NAME_DOS_ATTRIBUTE` backs DOS attributes and creation time. `XATTR_NAME_STREAM` prefixes alternate data stream xattrs. `XATTR_NAME_SD` stores NTACL data in the security namespace.

## Risks
These formats are compatibility contracts with Samba. Hash size/type changes or field layout changes can make existing stored metadata unreadable or silently invalidate ACL preservation.

## Test/Build Signals
Runtime tests should switch files between Samba and KSMBD, verify DOS attributes and creation times survive, confirm alternate data streams are addressable, and ensure NTACL hashes reject stale POSIX ACL state.
