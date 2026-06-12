# Research: sources/linux/fs/netfs/Makefile

## Purpose

This Makefile defines the object composition for the `netfs.o` library built when `CONFIG_NETFS_SUPPORT` is enabled. It collects the generic buffered/direct I/O helpers, request collection and retry logic, writeback machinery, rolling buffer support, optional statistics, and optional FS-Cache components.

## Important APIs/Data Structures

- `netfs-y` lists the core objects always linked into the netfs aggregate: buffered and direct read/write helpers, iterator helpers, locking, main/misc/object support, read collection/retry/single/page-private helpers, rolling buffers, and write collection/issue/retry.
- `netfs-$(CONFIG_NETFS_STATS)` conditionally adds `stats.o`.
- `netfs-$(CONFIG_FSCACHE)` conditionally adds FS-Cache cache, cookie, I/O, main, and volume objects.
- The procfs and FS-Cache stats objects are added only under `CONFIG_PROC_FS` plus `CONFIG_FSCACHE`, and `CONFIG_FSCACHE_STATS`.
- `obj-$(CONFIG_NETFS_SUPPORT) += netfs.o` makes the aggregate depend on the main support symbol.

## Control Flow

There is no runtime control flow. Kbuild expands `netfs-y` and conditional `netfs-*` variables into the final aggregate object. When `CONFIG_NETFS_SUPPORT` is disabled, the aggregate is not built. When FS-Cache and stats options are enabled, their corresponding objects become part of the same linked netfs module or built-in object.

## Dependencies

This file depends on Kbuild conventions for composite objects and on Kconfig symbols defined in the adjacent `Kconfig`. The object list assumes corresponding `.c` files exist in the same directory and that internal symbols shared across those objects are declared in netfs headers, especially the local `internal.h`.

## Integration Points

The Makefile is the build bridge between Kconfig and the netfs implementation files. It ensures exported APIs from `buffered_read.c`, `buffered_write.c`, `direct_read.c`, `direct_write.c`, and FS-Cache implementation files are present in the final kernel or module when filesystems select or depend on netfs support.

## Risks

Object ordering and conditional inclusion matter because core files can reference symbols compiled only under specific config combinations. Missing an object from `netfs-y` can produce unresolved symbols or silently omit helper behavior. Adding FS-Cache proc or stats files without their config guards would break builds where procfs or stats are disabled.

## Test/Build Signals

Useful build signals are successful `CONFIG_NETFS_SUPPORT=y/m` builds, plus matrix builds with `CONFIG_FSCACHE`, `CONFIG_PROC_FS`, `CONFIG_NETFS_STATS`, and `CONFIG_FSCACHE_STATS` toggled. Link-time unresolved symbol failures are the primary signal of Makefile/object-list drift.
