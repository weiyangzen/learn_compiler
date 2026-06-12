# Research: sources/linux/fs/nilfs2/namei.c

## Purpose

`namei.c` implements NILFS VFS pathname operations for directory inodes. It handles lookup, create, mknod, symlink, hard link, mkdir, unlink, rmdir, rename, and NFS export file-handle conversion.

The file wraps directory-entry changes in NILFS transactions so namespace mutations become part of the log-structured checkpoint/segment workflow.

## Important APIs/Data Structures

- `nilfs_add_nondir()` adds a directory entry for a newly allocated non-directory inode and instantiates the dentry on success.
- `nilfs_lookup()` resolves a child name with `nilfs_inode_by_name()` and loads the inode with `nilfs_iget()`.
- Creation operations: `nilfs_create()`, `nilfs_mknod()`, `nilfs_symlink()`, and `nilfs_mkdir()`.
- Link removal and replacement: `nilfs_do_unlink()`, `nilfs_unlink()`, `nilfs_rmdir()`, and `nilfs_rename()`.
- Link creation: `nilfs_link()` and `nilfs_add_link()`.
- Export helpers: `nilfs_get_parent()`, `nilfs_get_dentry()`, `nilfs_fh_to_dentry()`, `nilfs_fh_to_parent()`, and `nilfs_encode_fh()`.
- Operation tables exported from the file:
  - `nilfs_dir_inode_operations`
  - `nilfs_special_inode_operations`
  - `nilfs_symlink_inode_operations`
  - `nilfs_export_ops`
- `NILFS_FID_SIZE_NON_CONNECTABLE` and `NILFS_FID_SIZE_CONNECTABLE` define file-handle sizes around `struct nilfs_fid`.

## Control Flow

Lookup validates name length, searches the directory, and either returns a negative dentry or loads the referenced inode. If a directory entry references a deleted inode and `nilfs_iget()` reports `-ESTALE`, the code reports a filesystem error and returns `-EIO`.

Create-like operations begin a NILFS transaction, allocate a new inode, initialize operation tables and mapping operations, mark the inode dirty, add the directory entry, and commit. On failure, they abort the transaction and unwind link counts, new-inode state, and inode references.

Unlink searches for the exact directory entry, verifies that the on-disk inode number matches the target dentry inode, deletes the entry, updates ctime, decrements link count, marks changed inodes dirty, and commits the transaction.

Rename begins a transaction, locates the old entry, optionally locates `..` for directory moves, either replaces an existing target or adds a new target link, deletes the old entry, updates parent link counts and ctimes, and commits or aborts.

Export file-handle decoding looks up the root for the encoded checkpoint number, loads the inode, validates generation when supplied, and returns an alias dentry. Encoding stores checkpoint number, inode number, generation, and optionally parent inode/generation.

## Dependencies

This file includes the listed `nilfs.h` and the local export header. From `nilfs.h` it uses transaction APIs, inode allocation/loading, inode dirty marking, directory helper prototypes, file/symlink operation tables, error/warning logging, and inode state/root access through `NILFS_I()`.

It also depends on VFS dentry, inode, idmapped mount, file-handle, and page symlink APIs.

## Integration Points

- `nilfs_dir_inode_operations` is attached to directory inodes and is the main VFS entry point for namespace mutations.
- `nilfs_export_ops` integrates NILFS checkpoint-aware inodes with export/NFS-style file handles.
- Transactions begun here are completed by the segment-constructor machinery declared in `nilfs.h` and implemented in `segment.c`.
- New regular files receive `nilfs_file_inode_operations`, `nilfs_file_operations`, and `nilfs_aops`, making the namespace path connect to regular file and address-space behavior.
- Directory helpers declared in `nilfs.h` perform actual directory-page entry manipulation.

## Risks

- Link-count unwinding is delicate. Directory creation increments both parent and child links and must drop both on failure.
- Rename mixes old entry deletion, target replacement, directory `..` rewrites, and parent link counts; errors after partial updates rely on transaction abort semantics and dirty marking.
- `nilfs_do_unlink()` verifies the directory entry's inode number against the dentry inode. A mismatch returns `-EIO`, signaling possible metadata corruption.
- Symlink creation writes symlink contents before adding the dentry; failure after `page_symlink()` must drop the new inode cleanly.
- Export decoding depends on checkpoint roots remaining findable; stale checkpoint or generation mismatches intentionally become `-ESTALE`.
- Only `RENAME_NOREPLACE` is accepted beyond a plain rename. Other flags return `-EINVAL`.

## Test/Build Signals

- Build coverage checks VFS operation-table signatures, including idmapped mount parameters and rename flags.
- Runtime signals include successful create/link/unlink/mkdir/rmdir/rename sequences across checkpoints, correct link counts after failures, and valid lookup of existing and negative dentries.
- Export-related signals include stable file-handle round trips for current and snapshot roots, and `-ESTALE` for invalid checkpoint/inode/generation combinations.
- Error-path tests should exercise overlong names, non-empty rmdir, replacing directories, and stale directory entries.
