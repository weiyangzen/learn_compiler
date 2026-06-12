# Research: sources/linux/drivers/md/bcache/Makefile

## Purpose
This Makefile builds the bcache aggregate object from its implementation files when `CONFIG_BCACHE` is selected.

## Important APIs/Data Structures
`obj-$(CONFIG_BCACHE) += bcache.o` declares the aggregate. `bcache-y` lists core implementation units: allocation, bset, btree, debug, extents, I/O, journal, moving GC, requests, stats, superblock, sysfs, trace, util, writeback, and feature support.

## Control Flow
Kbuild links all files in `bcache-y` into `bcache.o`. There are no conditional per-file additions in this Makefile, so feature-specific compilation is handled inside source files or Kconfig-controlled preprocessor blocks.

## Dependencies
The Makefile depends on `CONFIG_BCACHE` from `drivers/md/bcache/Kconfig`. Source files depend on block layer, closures, CRC64, btree metadata structures, and sysfs/debug infrastructure.

## Integration Points
The parent MD Makefile includes this directory through `obj-$(CONFIG_BCACHE) += bcache/`. The aggregate object exposes the full bcache device/cache-set implementation to the kernel build.

## Risks
Because all implementation files are linked together, unresolved symbols in any listed file break the whole bcache build. Link ordering inside `bcache-y` is less obviously documented than MD personality ordering, so init/exit dependencies should remain explicit in code.

## Test/Build Signals
`CONFIG_BCACHE=y` should link bcache into the kernel; `CONFIG_BCACHE=m` should produce `bcache.ko`. Compile coverage should include all listed source objects.
