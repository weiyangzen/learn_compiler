# Research: sources/linux/drivers/firmware/google/memconsole.c

## Purpose
Provides the architecture-independent sysfs wrapper for Google memory console providers.

## Important APIs/data structures
`memconsole_bin_attr` names the binary sysfs file `log` under `firmware_kobj`. A provider-supplied `read_func` backs binary reads.

## Control flow
`memconsole_setup()` installs the provider read callback. `memconsole_sysfs_init()` creates `/sys/firmware/log`. `memconsole_exit()` removes it.

## Dependencies
Uses sysfs binary attributes, `firmware_kobj`, and module exports.

## Integration points
Called by both coreboot and x86 legacy memconsole providers.

## Risks
Only one global read function and one global sysfs file exist. Multiple providers would conflict if enabled and active at the same time.

## Test/build signals
Selected by provider Kconfig symbols. Runtime test is reading `/sys/firmware/log` and confirming provider-specific content.
