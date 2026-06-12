# Research: sources/linux/fs/orangefs/Makefile

## Purpose
This Makefile defines how the OrangeFS filesystem is linked into the kernel or built as a module. It maps `CONFIG_ORANGEFS_FS` to the composite `orangefs.o` object.

## Important APIs and Data Structures
The Kbuild variables are `obj-$(CONFIG_ORANGEFS_FS)` and `orangefs-objs`. The composite includes ACL, file, cache, utility, xattr, dcache, inode, sysfs, module, superblock, device-request, namei, symlink, directory, buffer-map, debugfs, and waitqueue objects.

## Control Flow
When `CONFIG_ORANGEFS_FS` is enabled, Kbuild links `orangefs.o` from the listed object files. `orangefs-mod.o` supplies module initialization and filesystem registration, while the other objects provide VFS operations, upcall/downcall transport, sysfs/debugfs controls, and cache support.

## Dependencies
The file depends on Kbuild composite-object behavior and `CONFIG_ORANGEFS_FS` from Kconfig. It also assumes all listed implementation files compile together with shared headers such as `orangefs-kernel.h`, `orangefs-dev-proto.h`, `upcall.h`, `downcall.h`, and `protocol.h`.

## Integration Points
This is the build integration point for the OrangeFS filesystem directory. It controls whether files in this work item, plus additional OrangeFS implementation files listed here, participate in the final module or built-in object.

## Risks
Object ordering and membership matter because `orangefs-mod.o` references initialization functions and globals provided by peer objects. Adding or removing source files without updating `orangefs-objs` can produce unresolved symbols or silently omit functionality such as sysfs/debugfs or request-device handling.

## Test and Build Signals
Build validation is enabling `CONFIG_ORANGEFS_FS=y` or `m` and confirming that `orangefs.o` links with all listed components. Runtime smoke signals are module load, `/dev/pvfs2-req` character device registration, `/sys/fs/orangefs` creation, debugfs creation, and registration of the `pvfs2` filesystem type.
