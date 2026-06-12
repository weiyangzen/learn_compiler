# Research: sources/linux/fs/f2fs/Makefile

## Purpose

This Makefile defines how the F2FS filesystem object is assembled from mandatory and optional source files according to Kconfig symbols.

## Important APIs/Data Structures

- `obj-$(CONFIG_F2FS_FS) += f2fs.o` builds the aggregate filesystem object.
- Mandatory `f2fs-y` objects include directory, file, inode, name lookup, hashing, superblock, inline data, checkpoint, GC, data, node, segment, recovery, shrinker, extent cache, and sysfs support.
- Optional objects include `debug.o`, `xattr.o`, `acl.o`, `verity.o`, `compress.o`, and `iostat.o`.

## Control Flow

The kernel build system expands `f2fs-y` and `f2fs-$(CONFIG_...)` variables into the list of objects linked into `f2fs.o`. When `CONFIG_F2FS_FS` is disabled, none of these objects are built as the F2FS module/built-in target.

## Dependencies

This file depends on Kbuild conventions and Kconfig symbols defined in `Kconfig` or elsewhere, including `CONFIG_FS_VERITY`.

## Integration Points

- Matches feature gates in F2FS source files.
- Ensures core files such as `checkpoint.o`, `data.o`, `node.o`, and `segment.o` are always present when F2FS is enabled.
- Adds `compress.o` only when filesystem compression is configured.

## Risks

- Missing an object here can create unresolved symbols or silently omit expected functionality.
- Adding an optional object under the wrong config symbol can break minimal builds.
- Mandatory-object ordering is usually not semantically important for linking, but grouping communicates subsystem dependencies to maintainers.

## Test/Build Signals

- Compile F2FS as built-in and module.
- Exercise feature-specific build combinations matching `Kconfig`, especially xattr/ACL/security and compression/verity toggles.
