# Research: sources/linux/fs/ramfs/file-mmu.c

## Purpose
`file-mmu.c` supplies ramfs regular-file operations for MMU systems. It mostly delegates to generic page-cache file helpers because ramfs stores contents in the page cache.

## Important APIs/data structures
The file defines `ramfs_file_operations` and `ramfs_file_inode_operations`. File operations include generic read/write iterators, `generic_file_mmap_prepare`, `noop_fsync`, splice helpers, `generic_file_llseek`, and a local `ramfs_mmu_get_unmapped_area` wrapper. Inode operations use `simple_setattr` and `simple_getattr`.

## Control flow
VFS regular-file operations dispatch directly to generic helpers. `ramfs_mmu_get_unmapped_area` calls `mm_get_unmapped_area`, keeping ramfs in the normal MMU mapping path. There is no ramfs-specific data I/O logic in this file.

## Dependencies
It depends on generic filemap, mmap, splice, seek, and simple inode helpers. It also depends on `internal.h` for the shared exported operation declarations and on `inode.c` to attach these operations to regular inodes.

## Integration points
The ramfs Makefile selects this file when `CONFIG_MMU=y`. `ramfs_get_inode` in `inode.c` installs `ramfs_file_inode_operations` and `ramfs_file_operations` for regular files.

## Risks
The simplicity means behavior is inherited from generic VFS helpers. Risks center on incorrect mmap preparation, missing operation coverage expected by VFS, or diverging from the no-MMU implementation's symbol names.

## Test/build signals
Build signal is successful `CONFIG_MMU=y` ramfs linkage. Runtime signals include creating files, read/write, mmap, splice, llseek, setattr/getattr, and verifying `fsync` is a no-op.
