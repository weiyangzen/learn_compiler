# Research: sources/linux/drivers/firmware/google/memconsole.h

## Purpose
Declares the shared Google memory console interface used by provider drivers.

## Important APIs/data structures
Functions are `memconsole_setup()`, `memconsole_sysfs_init()`, and `memconsole_exit()`.

## Control flow
No executable logic. Providers install a read callback, create sysfs, and later tear it down.

## Dependencies
Depends on Linux `types.h` for `ssize_t`, `loff_t`, and `size_t`.

## Integration points
Included by `memconsole-coreboot.c` and `memconsole-x86-legacy.c`.

## Risks
The API has no explicit context object, so it assumes a single active provider.

## Test/build signals
Compile coverage follows `CONFIG_GOOGLE_MEMCONSOLE`.
