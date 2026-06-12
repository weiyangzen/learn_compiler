# Research: sources/linux/fs/ocfs2/sysfile.h

## Purpose
This header exposes the OCFS2 system file inode lookup API to the rest of the filesystem.

## Important APIs and Data Structures
`ocfs2_get_system_file_inode(struct ocfs2_super *osb, int type, u32 slot)` returns a referenced VFS inode for a global or slot-local system file. The caller supplies the mounted OCFS2 superblock, a system inode type constant, and either a concrete slot or `OCFS2_INVALID_SLOT` depending on the inode class.

## Control Flow
Callers include this header, request a system inode when they need to lock or inspect a filesystem-internal resource, and later release the returned reference with `iput()`. The implementation in `sysfile.c` handles cache lookup, lazy local cache allocation, directory lookup, and inode loading.

## Dependencies
The declaration depends on `struct ocfs2_super`, `struct inode`, and system inode constants defined in surrounding OCFS2 headers. The header itself stays small to avoid exposing system inode cache internals.

## Integration Points
Mount, quota, journal, slot, allocation, local allocation, truncate, and metadata management code use this API to access well-known OCFS2 system files without duplicating name formatting and lookup logic.

## Risks
The API returns `NULL` rather than an encoded errno on failure, so callers must map failures to context-appropriate errors and log enough detail. Passing an invalid slot for local system files or a meaningless slot for global files can lead to lookup errors or assertions in the implementation.

## Test and Build Signals
Build signals include all system-file users resolving this single declaration. Runtime signals include successful retrieval of global and local system files during mount, correct reference balancing by callers, and clear error behavior when a required system inode is absent or corrupt.
