# Research: sources/linux/fs/adfs/Makefile

## Purpose
Defines the ADFS filesystem composite object list.

## Important APIs/data structures
Builds `adfs.o` for `CONFIG_ADFS_FS` from `dir.o`, `dir_f.o`, `dir_fplus.o`, `file.o`, `inode.o`, `map.o`, and `super.o`.

## Control flow
Kbuild links all ADFS implementation pieces into one filesystem object when configured.

## Dependencies
Depends on `CONFIG_ADFS_FS` from `Kconfig` and the listed source files.

## Integration points
Connects common directory code, F/F+ directory format handlers, file/inode/map/superblock code into the ADFS driver.

## Risks
Leaving a source out of `adfs-objs` would break references from `adfs.h` operation tables. Adding write support without corresponding object code would fail or leave runtime stubs.

## Test/build signals
Build signal is successful creation of `adfs.o` when ADFS is enabled.
