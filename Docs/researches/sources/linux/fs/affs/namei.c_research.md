# Research: sources/linux/fs/affs/namei.c

## Purpose
Implements AFFS name hashing/comparison, lookup, create/mkdir/symlink/link/unlink/rmdir, rename/exchange, and NFS export handle support.

## Important APIs/data structures
- Dentry operations `affs_dentry_operations` and `affs_intl_dentry_operations` provide case-folding hash/compare rules.
- `affs_hash_name()` computes AFFS on-disk hash bucket indices.
- `affs_find_entry()` walks directory hash chains to find a matching BSTR name.
- VFS inode operations include `affs_lookup`, `affs_create`, `affs_mkdir`, `affs_symlink`, `affs_link`, `affs_unlink`, `affs_rmdir`, and `affs_rename2`.
- `affs_export_ops` supports NFS file handles.

## Control flow
Lookup locks the directory, finds a header by hash-chain walk, stores the real header block in `d_fsdata`, resolves link files to original inode numbers, and splices the inode alias. Create and mkdir allocate inodes, initialize modes/ops, convert protection bits, and add entries. Symlink creation normalizes absolute paths with volume prefix and dot segments into the header table area. Rename optionally removes an existing destination, removes the old header from its hash chain, rewrites the name, and inserts it into the target directory; exchange removes and reinserts both headers with swapped names.

## Dependencies
Depends on `affs_check_name/copy_name`, hash insertion/removal, inode allocation/lookup, protection conversion, `AFFS_HEAD/Tail`, mount flags for international case folding and truncation, and VFS export helpers.

## Integration points
Assigned through `affs_dir_inode_operations` in `dir.c`. Dentry ops are selected in `super.c` based on `SF_INTL`. Link/unlink paths call `amigaffs.c` for hash/link-chain mutation.

## Risks
AFFS name matching ignores characters beyond 30 unless no-truncate is enabled, which can surprise VFS users and collision tests. Rename has a TODO about moving entries back on insertion failure, so failure atomicity is limited. Exchange does not preserve the first insert error if the second insert overwrites `retval`. Directory links are disabled/commented.

## Test/build signals
Tests should cover case-insensitive lookup in normal and international modes, long-name truncation/no-truncation, hardlinks, symlink normalization, rename over existing files, `RENAME_EXCHANGE`, export handle lookup, and hash-chain integrity after failures.
