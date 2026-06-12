# Research: sources/linux/include/linux/devcoredump.h

## Purpose
`devcoredump.h` declares the device coredump API for exposing driver crash data to userspace through the device core, with timeout-based cleanup.

## Important APIs/data structures
`DEVCD_TIMEOUT` is the default five-minute retention interval. `_devcd_free_sgtable()` frees pages and chained scatterlist tables. Enabled APIs include `dev_coredumpv()`, `dev_coredumpm_timeout()`, `dev_coredumpsg()`, and `dev_coredump_put()`. `dev_coredumpm()` is an inline wrapper using the default timeout and caller-provided read/free callbacks.

## Control flow
A driver that detects device failure packages data as a vmalloc buffer, custom read/free object, or scatterlist and calls the matching devcoredump function. The framework exposes it until userspace reads it or the timeout expires. Disabled builds immediately free supplied data through the appropriate free path.

## Dependencies
It depends on device and module structures, vmalloc, scatterlist iteration, slab allocation, pages, and `CONFIG_DEV_COREDUMP`.

## Integration points
It integrates driver crash diagnostics with sysfs/uevent-based userspace collection. `struct device_driver` has a coredump callback slot that can feed into this API.

## Risks
If a previous coredump is unread, a new one may be discarded by the framework. Disabled builds still consume ownership and free data, so callers must not reuse buffers after calling. Scatterlist freeing assumes chained tables are passed only once from the first table.

## Test/build signals
Build signals include coredump enabled and disabled configurations. Runtime signals include coredump uevents, userspace reads, timeout cleanup, duplicate-dump handling, and correct freeing for vmalloc, custom, and scatterlist payloads.
