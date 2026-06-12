# Research: sources/linux/fs/debugfs/Makefile

## Purpose
Builds the debugfs filesystem object when `CONFIG_DEBUG_FS` is enabled.

## Important APIs/Data Structures
Defines `debugfs-objs := inode.o file.o` and adds the composite `debugfs.o` through `obj-$(CONFIG_DEBUG_FS)`.

## Control Flow
Kbuild compiles `inode.c` and `file.c` into `debugfs.o` only for debugfs-enabled configurations.

## Dependencies
Depends on the `CONFIG_DEBUG_FS` Kconfig symbol and the object-local split between filesystem/inode lifecycle and file-operation helpers.

## Integration Points
Connects the debugfs mount/create/remove implementation in `inode.o` with typed file/proxy helpers in `file.o`.

## Risks
Any symbol split between `inode.c` and `file.c` must be represented here; omitting either object would break exported debugfs APIs or internal proxy operation references.

## Test/Build Signals
Expected build signal is `obj-$(CONFIG_DEBUG_FS) += debugfs.o`; `CONFIG_DEBUG_FS=n` should exclude both object files.
