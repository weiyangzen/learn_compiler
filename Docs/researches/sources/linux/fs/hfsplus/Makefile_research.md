# Research: sources/linux/fs/hfsplus/Makefile

## Purpose
Lists the object files that compose the HFS+ filesystem module and its optional KUnit test object.

## Important APIs/Data Structures
`obj-$(CONFIG_HFSPLUS_FS) += hfsplus.o` builds the filesystem. `hfsplus-objs` aggregates superblock, options, inode, ioctl, extents, catalog, dir, B-tree, Unicode, wrapper, bitmap, partition, attributes, and xattr objects. `obj-$(CONFIG_HFSPLUS_KUNIT_TEST) += unicode_test.o` adds the test object.

## Control Flow
No runtime flow. Kbuild links the listed objects into `hfsplus.o` when the config symbol is enabled.

## Dependencies
Depends on Kconfig symbols from `Kconfig` and on all listed source files being available and ABI-compatible through shared HFS+ headers.

## Integration Points
This is the build manifest connecting the files in this research subset with non-listed HFS+ files such as `super.c`, `inode.c`, `unicode.c`, xattr handlers, and wrapper/partition code.

## Risks
Omitting an object from `hfsplus-objs` would produce unresolved symbols or missing functionality. Optional test object only covers Unicode helpers, not B-tree/catalog mutation paths.

## Test/Build Signals
Primary signal is a successful kernel or module build with `CONFIG_HFSPLUS_FS`. Optional KUnit signal is successful `unicode_test.o` build and test execution.
