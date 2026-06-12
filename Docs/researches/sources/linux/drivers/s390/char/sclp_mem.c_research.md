# Research: sources/linux/drivers/s390/char/sclp_mem.c

## Purpose
Implements memory hotplug support via SCLP storage assignment, attachment, and firmware sysfs controls.

## Important APIs/Data Structures
Tracks storage increments in `struct memory_increment` and sysfs objects in `struct sclp_mem`. SCCBs include assign-storage and attach-storage layouts. Exports `arch_get_memory_phys_device()` for mapping PFNs to SCLP storage increment IDs.

## Control Flow
Boot setup reads storage information for each storage ID, records assigned and standby increments, synthesizes missing standby increments, and creates `/sys/firmware/memory/memoryN` objects. Writing `config` attaches missing storage IDs, assigns or unassigns increments for a memory block, adds/removes Linux memory, and updates state. Writing `memmap_on_memory` toggles a future add-memory option only before the memory block exists.

## Dependencies
Depends on SCLP sync requests, early-populated `sclp.rnmax/rzm/facilities`, memory hotplug APIs, device hotplug locks, page-state initialization, KASAN shadow handling, kobjects/ksets, and firmware sysfs.

## Integration Points
Connects SCLP standby storage to Linux memory hotplug. `arch_get_memory_phys_device()` is used by generic memory code for physical device IDs.

## Risks
Storage assignment and Linux memory add/remove must remain synchronized; add failure rolls back assignment. Removal requires the memory block to be offline. The code assumes ident-map reachability for standby ranges.

## Test/Build Signals
Runtime signals include firmware memory sysfs objects, successful Read Storage Info responses, assign/unassign response codes `0x0020/0x0120`, memory block add/remove events, and `-EBUSY` for online removal attempts.
