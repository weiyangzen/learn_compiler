# Research: sources/linux/fs/minix/file.c

## Purpose
`file.c` defines regular-file operations for the MINIX filesystem and implements file attribute changes that affect size. It mostly delegates data I/O to generic VFS/pagecache helpers while ensuring MINIX metadata buffers are synchronized and block mappings are truncated correctly.

## Important APIs and Data Structures
The key function is `minix_fsync()`, which flushes file data and MINIX metadata buffers via `mmb_fsync()` and `minix_i(inode)->i_metadata_bhs`. The published `minix_file_operations` table supplies generic llseek, read, write, mmap preparation, fsync, and splice-read operations.

`minix_setattr()` is the main inode operation in `minix_file_inode_operations`, paired with `minix_getattr` from another MINIX source. It operates on `struct iattr`, `struct dentry`, and the target `struct inode`.

## Control Flow
Regular file reads and writes enter generic VFS helpers from the operations table. `fsync` calls `minix_fsync()`, which delegates to `mmb_fsync()` with the file's metadata buffer-head list.

Attribute changes enter `minix_setattr()`. It first validates the change through `setattr_prepare()` using `nop_mnt_idmap`. For size changes, it calls `inode_newsize_ok()`, updates i_size with `truncate_setsize()`, and calls `minix_truncate()` to release or adjust block mappings. It then copies remaining attributes with `setattr_copy()` and marks the inode dirty.

## Dependencies
This file depends on `minix.h`, buffer-head metadata syncing, VFS generic file helpers, inode attribute helpers, and MINIX-specific `minix_truncate()`, `minix_getattr()`, and `minix_i()` definitions.

## Integration Points
The operations tables are installed by MINIX inode setup code for regular files. File sync integrates with metadata buffer tracking maintained by MINIX block mapping/tree code. Size changes integrate with block allocation/freeing through `minix_truncate()` and dirty inode writeback.

## Risks
Because most operations are generic, MINIX correctness depends on its address-space and block-mapping code matching generic helper expectations. `minix_setattr()` uses `nop_mnt_idmap`, so idmapped mount behavior follows the filesystem's simple mapping assumptions. Truncation must occur after i_size update and before attribute copy dirties the inode; changing ordering could leak blocks or expose stale size.

## Test and Build Signals
Runtime tests should read/write regular files, mmap files, splice reads, fsync after metadata changes, truncate up and down, chmod/chown/timestamp changes, and verify block freeing after truncation. Build signals are valid references to generic file helpers and MINIX inode operations from the inode setup code.
