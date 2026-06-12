# Research: sources/linux/fs/btrfs/Makefile

## Purpose
This Makefile defines how the Btrfs filesystem module/object is compiled, which warning flags apply to the subdirectory, and which optional source files are linked based on Kconfig options.

## Important APIs/Data Structures
- `obj-$(CONFIG_BTRFS_FS) := btrfs.o` makes `btrfs.o` the aggregate object for the filesystem.
- `btrfs-y` lists the core object files, including `accessors.o`, `async-thread.o`, `xattr.o`, `inode.o`, `transaction.o`, `volumes.o`, compression implementations, send/receive support, and many tree/extent helpers.
- Conditional additions include `acl.o`, `ref-verify.o`, `zoned.o`, `verity.o`, and many `tests/*.o` files.
- `subdir-ccflags-y` and `condflags` define a stricter warning profile for the directory.

## Control Flow
Build flow is declarative. When `CONFIG_BTRFS_FS` is enabled, kbuild links all `btrfs-y` objects into `btrfs.o`. Optional config variables append additional objects. If `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` is enabled, multiple test objects are added; zoned tests are added only when both sanity tests and `CONFIG_BLK_DEV_ZONED=y` are true.

## Dependencies
The Makefile depends on symbols defined in `sources/linux/fs/btrfs/Kconfig` and global kernel kbuild behavior. Compiler-specific warning flags are added only through `$(call cc-option, ...)` for flags supported by the active compiler.

## Integration Points
This file is the build bridge between Kconfig selections and C files in the Btrfs directory. For this work item, it explicitly includes `accessors.o` and `async-thread.o` in the core build, and includes `acl.o` only under `CONFIG_BTRFS_FS_POSIX_ACL`.

## Risks
- Missing an object from `btrfs-y` causes unresolved symbols or disabled functionality.
- Adding warning flags directory-wide can surface issues in unrelated files and affect W= style builds.
- Optional test objects depend on internal test infrastructure; config mismatches can create link errors.
- Conditional zoned test inclusion is nested under `ifeq ($(CONFIG_BLK_DEV_ZONED),y)`, so module-valued or non-`y` cases behave differently.

## Test/Build Signals
Signals include successful Btrfs built-in and module builds, ACL-enabled/disabled builds, debug/zoned/verity builds, sanity-test builds, and compiler warning cleanliness under the configured `subdir-ccflags-y`.
