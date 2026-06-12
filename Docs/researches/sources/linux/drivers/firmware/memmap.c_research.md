# Research: sources/linux/drivers/firmware/memmap.c

## Purpose
Maintains firmware memory-map entries and exposes them under `/sys/firmware/memmap`.

## Important APIs/data structures
`firmware_map_entry` stores start, inclusive end, type, list node, and kobject. Exports `firmware_map_add_hotplug()`, `firmware_map_add_early()`, and `firmware_map_remove()`.

## Control flow
Early callers allocate entries from memblock and add them to an internal list. Late init creates sysfs entries for all collected ranges. Hotplug add reuses bootmem-backed entries where possible or allocates a new one, then creates sysfs immediately. Remove deletes the list entry and drops the kobject.

## Dependencies
Uses firmware kobject, sysfs/kobject APIs, memblock, spinlocks, memory hotplug annotations, lists, and `firmware-map.h`.

## Integration points
Architecture memory-map code calls these helpers to publish firmware ranges for userspace inspection.

## Risks
Start/end conversion is subtle: public add APIs take exclusive end, while stored entries use inclusive end. Bootmem-backed storage is kept for reuse after hot-remove because it cannot be freed normally.

## Test/build signals
Runtime test is presence and correctness of `/sys/firmware/memmap/<n>/{start,end,type}` entries before and after memory hotplug add/remove.
