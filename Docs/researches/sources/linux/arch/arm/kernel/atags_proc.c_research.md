# Research: sources/linux/arch/arm/kernel/atags_proc.c

## Purpose
Preserves a copy of the early ATAG block and exposes it later through `/proc/atags` for debugging and post-boot inspection.

## Important APIs/Data Structures
Defines `struct buffer`, `atags_copy[1536]`, `save_atags()`, `atags_read()`, and `init_atags_procfs()`. Uses `struct tag`, `tag_next()`, `proc_create_data()`, and `simple_read_from_buffer()`.

## Control Flow
`save_atags()` copies a fixed-size early snapshot before procfs is available. At `arch_initcall` time, `init_atags_procfs()` validates that the copy begins with `ATAG_CORE`, walks to the `ATAG_NONE` terminator, allocates a right-sized buffer, duplicates the data, and registers a read-only proc entry whose read handler serves the raw bytes.

## Dependencies
Depends on ATAG layout helpers from `asm/setup.h`, procfs, slab allocation, and the earlier call path in `atags_parse.c` that invokes `save_atags()`.

## Integration Points
Bridges early boot parsing with a later userspace-visible diagnostic interface. The proc inode stores the preserved blob via `pde_data()`.

## Risks
The static 1536-byte copy assumes the boot parameter block fits. Truncation would silently affect `/proc/atags`. Allocation or proc entry failure only removes observability, not boot correctness.

## Test/Build Signals
`arch_initcall(init_atags_procfs)` is the build-time registration signal. Runtime logs report missing ATAGs or allocation failure, and a working `/proc/atags` confirms end-to-end capture.
