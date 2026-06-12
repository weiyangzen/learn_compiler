# Research: sources/linux/fs/jffs2/dir.c

## Purpose
Implements JFFS2 directory file operations and inode operations: lookup, readdir, create, link, unlink, symlink, mkdir, rmdir, mknod, and rename.

## Important APIs/data structures
- `jffs2_dir_operations` wires VFS directory file operations.
- `jffs2_dir_inode_operations` wires VFS directory inode operations.
- Directory entries are `struct jffs2_full_dirent` lists sorted by name hash.
- Creation paths allocate `struct jffs2_raw_inode` and `struct jffs2_raw_dirent` records before writing nodes.
- Lower-level helpers include `jffs2_do_create()`, `jffs2_do_link()`, `jffs2_do_unlink()`, `jffs2_write_dnode()`, `jffs2_write_dirent()`, and `jffs2_add_fd_to_list()`.

## Control flow
Lookup hashes the requested name, walks the in-memory dirent list for the newest matching version, and resolves the target inode through `jffs2_iget()`. Readdir emits dots and then live dirents while skipping deletion dirents. Create, symlink, mkdir, and mknod allocate a new inode, write required metadata/data nodes, initialize security and ACLs where needed, write a parent dirent, link it into the parent dent list, and instantiate the dentry. Unlink/rmdir write deletion dirents and adjust link counts. Rename writes a new link first, handles any victim, then unlinks the old name.

## Dependencies
- Uses Linux VFS, dentry, inode, file lock, CRC, time, and slab APIs.
- Depends on JFFS2 inode/superblock wrappers and nodelist/write helpers.
- Integrates with ACL, xattr, security, ioctl, and fsync operations declared elsewhere.

## Integration points
- `fs.c` assigns these operation tables to directory inodes during iget and mkdir.
- Write helpers persist raw inode and dirent nodes to flash.
- `nodelist.c` maintains the sorted dirent lists and obsoletes older entries.
- VFS calls these methods for all namespace mutations on JFFS2 directories.

## Risks
- Multi-step operations are not fully atomic; rename explicitly notes the link-succeeded/unlink-failed hard-link risk.
- Error paths after writing an inode but before linking a dirent must call `iget_failed()` and rely on later cleanup.
- Directory emptiness checks depend on in-memory dirent lists containing only deletion records for removed children.
- Locking alternates between new inode semaphores, parent directory semaphores, and allocation reservations; ordering mistakes can deadlock.

## Test/build signals
- VFS tests for create/unlink/link/symlink/mkdir/rmdir/mknod/rename exercise this file.
- ENOSPC and allocation-failure tests are important because namespace operations reserve and complete flash space in phases.
- Build signals include current VFS signature compatibility for idmapped mount arguments and rename flags.
