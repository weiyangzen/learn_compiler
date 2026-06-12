# Research: sources/linux/fs/ocfs2/namei.h

## Purpose
`namei.h` declares the namespace and orphan-management interfaces implemented by OCFS2 name handling code. It is the small public header that lets other OCFS2 modules use directory inode operations and orphan-directory helpers without depending on `namei.c` internals.

## Important APIs/Data Structures
- `OCFS2_DIO_ORPHAN_PREFIX` and `OCFS2_DIO_ORPHAN_PREFIX_LEN` define the `dio-` prefix for direct-I/O orphan names.
- `extern const struct inode_operations ocfs2_dir_iops` exposes the directory VFS operation table.
- `ocfs2_get_parent()` supports parent lookup for export/NFS-style paths.
- `ocfs2_orphan_del()` removes an inode from a locked orphan directory.
- `ocfs2_create_inode_in_orphan()` allocates a new inode already linked into the orphan directory.
- `ocfs2_add_inode_to_orphan()` and `ocfs2_del_inode_from_orphan()` manage append direct-I/O orphan tracking.
- `ocfs2_mv_orphaned_inode_to_new()` moves an orphaned inode into a normal directory entry.

## Control Flow
The header itself has no executable control flow. It defines prototypes used by callers that coordinate with `namei.c`: create or move orphaned inodes, remove orphan records after recovery/truncate, and install OCFS2 directory inode operations in inode setup.

## Dependencies
The declarations reference `struct ocfs2_super`, `handle_t`, `struct inode`, `struct buffer_head`, and `struct dentry`. Those types are supplied by OCFS2 core headers and kernel VFS/journal headers in including translation units.

## Integration Points
- Included by `namei.c` for self-consistency and by other OCFS2 modules that need orphan APIs.
- Bridges directory operations to VFS via `ocfs2_dir_iops`.
- Bridges append-DIO/truncate/recovery code to orphan directory manipulation through the exported orphan helpers.

## Risks
- Prototype changes must stay synchronized with `namei.c` and all callers, especially around ownership of locked orphan inodes and buffer heads.
- The direct-I/O orphan prefix length is embedded in name buffer sizing; changing it requires auditing all fixed-size orphan name arrays.
- Callers must understand locking preconditions, especially `ocfs2_orphan_del()` expecting an already locked orphan directory.

## Test/Build Signals
- Build signals are type checking of all callers against these prototypes and successful linking against `namei.c`.
- Runtime signals are indirect: orphan cleanup, append-DIO recovery, NFS export parent lookup, and VFS directory operations must continue to call the expected interfaces.
