# Research: sources/linux/fs/hfs/Makefile

## Purpose
The HFS Makefile maps Kconfig selections to object files for the HFS filesystem module or built-in target and its optional KUnit test.

## Important APIs/data structures
`obj-$(CONFIG_HFS_FS) += hfs.o` defines the aggregate target. `hfs-objs` includes `balloc.o`, `bfind.o`, `bnode.o`, `brecord.o`, `btree.o`, `catalog.o`, `dir.o`, `extent.o`, `inode.o`, `attr.o`, `mdb.o`, `part_tbl.o`, `string.o`, `super.o`, `sysdep.o`, and `trans.o`. `obj-$(CONFIG_HFS_KUNIT_TEST) += string_test.o` adds the test object.

## Control flow
When `CONFIG_HFS_FS` is enabled, kbuild compiles all `hfs-objs` and links them into `hfs.o`. When KUnit testing is enabled, it additionally compiles and links `string_test.o` according to the test configuration.

## Dependencies
The object list depends on all HFS implementation files compiling against shared headers such as `hfs_fs.h` and `btree.h`. Kbuild supplies module/built-in linkage based on Kconfig.

## Integration points
The listed source files in this work item are part of the aggregate target: `attr.o`, `bfind.o`, `bitmap` functionality via allocator naming in related build files, and `bnode.o` are tied into the HFS filesystem image through this build specification.

## Risks
Missing an object from `hfs-objs` produces link-time undefined symbols; stale objects keep dead code in the module. The Makefile does not list `bitmap.o` by name in this snapshot, while the source file exists, so symbol references to `hfs_vbm_search_free` or `hfs_clear_vbm_bits` must be checked against the actual object naming/build setup.

## Test/build signals
Primary signals are successful `CONFIG_HFS_FS=y/m` builds and link completion without unresolved HFS symbols. KUnit build signals should verify `string_test.o` compiles when `CONFIG_HFS_KUNIT_TEST` is set.
