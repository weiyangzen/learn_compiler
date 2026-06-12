# Research: sources/linux/drivers/md/Makefile

## Purpose
This Makefile maps MD, RAID, bcache, and device-mapper Kconfig symbols to build objects and aggregate module composition.

## Important APIs/Data Structures
Aggregate object lists include `dm-mod-y`, `md-mod-y`, `raid456-y`, `linear-y`, and many target-specific lists such as `dm-cache-y`, `dm-thin-pool-y`, and `dm-verity-y`. `obj-$(CONFIG_BCACHE) += bcache/` delegates bcache builds to the subdirectory.

## Control Flow
Kbuild composes aggregate modules first from `*-y` lists, then includes objects based on `obj-$(CONFIG_...)`. Conditional `ifeq` blocks append built-in-only support files, such as `md-autodetect.o`, `dm-init.o`, `dm-uevent.o`, `dm-zone.o`, `dm-ima.o`, FEC/signature helpers, and audit support.

## Dependencies
The file depends on symbols from `drivers/md/Kconfig` and sub-Kconfigs. Some objects referenced here are in subdirectories selected by `obj-$(CONFIG_DM_PERSISTENT_DATA)`, `obj-$(CONFIG_DM_VDO)`, and `obj-$(CONFIG_DM_PCACHE)`.

## Integration Points
It is the build integration layer for the block stacking subsystem. RAID personalities must be linked before `md.o` as noted in the file, because personalities initialize themselves and MD may use them during auto-initialization.

## Risks
Link order is behaviorally significant for MD auto-initialization. Optional helper objects are appended to aggregate modules based on config state, so missed conditionals can produce unresolved symbols or missing runtime features.

## Test/Build Signals
Building representative configs should produce `md-mod`, RAID personality modules, `dm-mod`, selected DM target modules, and the bcache subdirectory when enabled. A built-in MD config should include `md-autodetect.o`.
