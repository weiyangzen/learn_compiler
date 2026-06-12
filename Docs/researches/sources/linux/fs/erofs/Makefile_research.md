# Research: sources/linux/fs/erofs/Makefile

## Purpose
This Makefile defines the EROFS object list and conditionally includes feature-specific objects according to Kconfig symbols.

## Important APIs/Data Structures
The base target is `erofs.o`, with required objects `super.o inode.o data.o namei.o dir.o sysfs.o`. Conditional additions include xattr, compression core and zmap/zdata/zutil, LZMA/DEFLATE/ZSTD decompressors, crypto acceleration, file-backed IO, fscache, and inode page-cache sharing.

## Control Flow
There is no runtime control flow. Kbuild expands `erofs-$(CONFIG_...)` lines into the linked object list.

## Dependencies
It depends on `CONFIG_EROFS_FS` and feature symbols defined in Kconfig. The object list assumes shared declarations in `internal.h`, `compress.h`, and on-disk definitions in `erofs_fs.h`.

## Integration Points
The Makefile ties together mount/superblock code, inode and data IO, directory/name lookup, sysfs, xattrs, compressed IO, external data modes, and page-cache sharing into one filesystem module or built-in unit.

## Risks
Mismatched conditional objects can produce unresolved references when headers expose feature-dependent externs. Adding a new compression algorithm or IO backend requires coordinated Kconfig and Makefile changes.

## Test/Build Signals
Build tests should enable and disable each EROFS feature symbol. Link errors involving `z_erofs_*`, `erofs_fileio_*`, `erofs_fscache_*`, or `erofs_ishare_*` indicate object aggregation or stub mismatch problems.
