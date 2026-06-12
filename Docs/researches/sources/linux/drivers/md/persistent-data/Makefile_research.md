# Research: sources/linux/drivers/md/persistent-data/Makefile

## Purpose
This Makefile assembles the device-mapper persistent-data library object. It maps `CONFIG_DM_PERSISTENT_DATA` to `dm-persistent-data.o` and lists the implementation objects that make up the library.

## Important APIs/data structures
The important build artifacts are `dm-persistent-data.o` and `dm-persistent-data-objs`. The object list includes arrays, bitsets, block manager, space-map variants, transaction manager, btree core, btree removal, and btree spine support.

## Control flow
When `CONFIG_DM_PERSISTENT_DATA` is enabled, kbuild links all listed objects into one composite object. The order exposes the intended layering: container objects, low-level manager objects, space maps, transaction manager, and btree pieces.

## Dependencies
This Makefile depends on the Kconfig symbol from `Kconfig` and on the source files named in `dm-persistent-data-objs`. It does not declare external libraries; those are handled by Kconfig and the kernel build.

## Integration points
Device-mapper targets consume the linked library as a single object/module rather than linking individual implementation pieces.

## Risks
Missing an object here would produce unresolved symbols, especially because many APIs are exported across the implementation files. Adding a new persistent-data source file without updating this list would silently omit it from the library.

## Test/build signals
Successful compilation of `dm-persistent-data.o` is the primary signal. Link failures around `dm_btree_*`, `dm_sm_*`, `dm_tm_*`, or `dm_bm_*` would point back to this object aggregation.
