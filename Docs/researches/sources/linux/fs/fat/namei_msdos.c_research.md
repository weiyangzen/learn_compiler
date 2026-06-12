# Research: sources/linux/fs/fat/namei_msdos.c

## Purpose
`namei_msdos.c` implements the MS-DOS 8.3-name filesystem front end: name formatting/comparison, lookup, create, unlink, mkdir, rmdir, rename, and filesystem registration for `"msdos"`.

## Important APIs/Data Structures
- `msdos_format_name()` converts user names to 11-byte on-disk 8.3 names and enforces `check=` and `dotsOK` rules.
- `msdos_find()` formats and scans a directory, including hidden-dot filtering.
- `msdos_dentry_operations` supplies hash and compare methods using formatted names.
- `msdos_dir_inode_operations` supplies VFS directory inode operations.
- `msdos_fs_type` registers the block-device filesystem type.

## Control Flow
Lookup serializes through `s_lock`, finds the formatted short name, and builds or returns a negative dentry. Create and mkdir reject existing formatted aliases, add one directory entry, build an inode, and instantiate the dentry. Rmdir verifies emptiness before removing entries and adjusting link counts. Unlink removes the entry, clears link count, and detaches the inode.

Rename formats old and new names, optionally changes only the hidden attribute for `.foo`/`foo` alias cases, otherwise creates or reuses the target entry, reattaches the inode at the new `i_pos`, updates `..` for moved directories, removes the old entry, and attempts rollback on sync failures.

## Dependencies
This file depends on `fat.h` for directory scanning/mutation, inode construction, timestamp conversion, attribute helpers, and superblock fill. It also uses VFS dentry and module registration APIs.

## Integration Points
It is one of the two front ends over the shared FAT core. Its `setup()` function installs MS-DOS directory operations and dentry operations before `fat_fill_super()` finishes mounting. It shares file setattr/getattr/update_time behavior with regular FAT files.

## Risks
8.3 formatting has many compatibility rules: strict mode rejects uppercase and extra punctuation, `0xE5` must be remapped, trailing spaces are invalid, and dot-hidden behavior can create alias conflicts. Rename rollback can still report filesystem corruption if data cluster or `..` updates become inconsistent. All mutations rely on `s_lock` serialization.

## Test/Build Signals
No direct tests are present. Signals come from mounting `"msdos"`, lookup/create/rename cases under `check=`, `dotsOK`, `nocase`, directory link counts, and flush behavior. Build signal is module registration through `module_init(init_msdos_fs)`.
