# Research: sources/linux/mm/damon/sysfs-common.c

## Purpose
This file provides shared implementation for DAMON sysfs helpers, currently the global sysfs lock and a reusable unsigned-long range kobject type.

## Important APIs/Data Structures
- `DEFINE_MUTEX(damon_sysfs_lock)` serializes sysfs hierarchy mutation and selected state reads.
- `damon_sysfs_ul_range_alloc()` allocates a `struct damon_sysfs_ul_range` with `min` and `max` values.
- `damon_sysfs_ul_range_ktype` exposes `min` and `max` as read/write sysfs attributes.
- `damon_sysfs_ul_range_release()` frees range objects through kobject lifetime management.

## Control Flow
Callers allocate a range object, initialize it as a kobject under their directory, and rely on the ktype to expose `min` and `max`. Store handlers parse unsigned long values with `kstrtoul()` and update the object. Release is called when the kobject reference count reaches zero.

## Dependencies
The file depends on Linux slab allocation, kobject sysfs operations, `kstrtoul()`, `sysfs_emit()`, and the declarations in `sysfs-common.h`.

## Integration Points
The range ktype is reused by `sysfs.c` for monitoring region-count bounds and by `sysfs-schemes.c` for access-pattern size/access/age ranges. The global lock is used by both major sysfs implementation files to avoid concurrent directory reshaping and command execution.

## Risks
The range helper validates parsing but not semantic ordering; callers must check `min <= max` where required. Because the lock is global, long operations under it can block unrelated DAMON sysfs changes. Kobject ownership requires callers to pair directory creation and `kobject_put()` correctly.

## Test/Build Signals
Build signals are references from `sysfs.c` and `sysfs-schemes.c` to the exported ktype and lock. Runtime signals include working `min`/`max` files under DAMON sysfs range directories. Related sysfs behavior is indirectly exercised by the DAMON sysfs KUnit test.
