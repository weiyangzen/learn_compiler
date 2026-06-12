# Research: sources/linux/fs/gfs2/acl.h

## Purpose
Declares the GFS2 POSIX ACL interface and the maximum ACL entry calculation used by `acl.c` and inode operation setup.

## Important APIs and Data Structures
- `GFS2_ACL_MAX_ENTRIES(sdp)` computes the maximum ACL entries from filesystem block-size shift.
- `gfs2_get_acl()`, `__gfs2_set_acl()`, and `gfs2_set_acl()` are declared for cross-file use.

## Control Flow
The header has no executable control flow. It establishes the call contract for ACL get/set helpers and exposes the size limit macro to callers.

## Dependencies
Includes `incore.h`, which supplies GFS2 in-core superblock and inode context used by the macro and function signatures.

## Integration Points
Included by `acl.c` and by GFS2 files that install inode ACL operations. It is part of the internal contract between VFS inode operation setup and the ACL implementation.

## Risks
The maximum-entry macro encodes storage assumptions; changing it without xattr format considerations could allow ACLs too large for on-disk storage. Prototype drift would break inode operation assignments.

## Test and Build Signals
Build signals are successful compilation of ACL callers and matching function signatures. Runtime signals are inherited from `acl.c`, especially enforcement of `GFS2_ACL_MAX_ENTRIES()`.
