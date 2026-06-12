# Research: sources/linux/drivers/md/bcache/Kconfig

## Purpose
This file defines bcache configuration options. It enables block devices to act as caches for other block devices and exposes developer/debug and async registration toggles.

## Important APIs/Data Structures
The main symbol is `BCACHE`, a tristate selecting `CRC64` and `CLOSURES` and optionally `BLOCK_HOLDER_DEPRECATED` when sysfs is present. `BCACHE_DEBUG` enables extra expensive runtime checks. `BCACHE_ASYNC_REGISTRATION` adds asynchronous registration through `/sys/fs/bcache/register_async`.

## Control Flow
`BCACHE_DEBUG` and `BCACHE_ASYNC_REGISTRATION` only appear when `BCACHE` is enabled. The options do not define runtime code directly but drive preprocessor paths and Makefile inclusion.

## Dependencies
Bcache depends on block-layer infrastructure through the parent MD menu. It selects CRC64 checksumming and closure primitives used by bcache metadata and async control flow.

## Integration Points
The parent `drivers/md/Kconfig` sources this file, and `drivers/md/Makefile` descends into `drivers/md/bcache/` when `CONFIG_BCACHE` is enabled. Debug configuration affects bset and btree validation paths.

## Risks
`BCACHE_DEBUG` should not be enabled in normal production configs because it activates expensive checks. Async registration changes user-visible registration timing and shifts work into a kernel workqueue.

## Test/Build Signals
Expected build output is the bcache aggregate object/module when `CONFIG_BCACHE` is enabled. Debug builds should compile additional validation calls guarded by `CONFIG_BCACHE_DEBUG`, and async-registration builds should expose the extra sysfs file.
