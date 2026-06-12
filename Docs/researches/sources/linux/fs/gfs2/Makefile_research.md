# Research: sources/linux/fs/gfs2/Makefile

## Purpose
Defines how the GFS2 filesystem is compiled and linked from its component object files.

## Important APIs and Data Structures
- `ccflags-y := -I$(src)` adds the source directory to include search paths.
- `obj-$(CONFIG_GFS2_FS) += gfs2.o` links the main filesystem object when configured.
- `gfs2-y` lists core objects including ACLs, block mapping, directories, glocks, logging, inode, quota, recovery, resource groups, superblock, transactions, and utilities.
- `gfs2-$(CONFIG_GFS2_FS_LOCKING_DLM) += lock_dlm.o` conditionally adds clustered DLM locking.

## Control Flow
Kbuild evaluates `CONFIG_GFS2_FS`; if enabled, it compiles all objects in `gfs2-y` into `gfs2.o`. If DLM locking is enabled, `lock_dlm.o` is appended before final link.

## Dependencies
Depends on the Kconfig symbols defined in `Kconfig` and on all listed source files exporting compatible cross-file symbols.

## Integration Points
Connects the files in this work item (`acl.o`, `aops.o`, `bmap.o`, `dentry.o`, `dir.o`, and `export.o`) with the rest of the GFS2 implementation. The include flag supports local headers such as `gfs2.h`, `incore.h`, `dir.h`, and `bmap.h`.

## Risks
Object ordering is usually not semantically significant in Kbuild, but missing any listed core object would cause link failures or absent operation tables. DLM object selection must match the Kconfig dependency rules.

## Test and Build Signals
Build output should include `fs/gfs2/gfs2.o` when `CONFIG_GFS2_FS` is enabled and should include `lock_dlm.o` only when `CONFIG_GFS2_FS_LOCKING_DLM` is set. Link errors identify missing cross-file APIs or stale prototypes.
