# Research: sources/linux/drivers/zorro/zorro.c

## Purpose
Implements Zorro bus enumeration, resource registration, and Zorro II RAM availability tracking for Amiga systems.

## Important APIs/data structures
Important globals are `zorro_num_autocon`, `zorro_autocon_init`, `zorro_autocon`, and exported bitmap `zorro_unused_z2ram`. Key APIs/helpers are `zorro_find_device`, `mark_region`, `zorro_find_parent_resource`, `amiga_zorro_probe`, and `amiga_zorro_init`.

## Control flow
The platform probe allocates a flexible `struct zorro_bus`, registers the bus device, converts boot-time AutoConfig records into `struct zorro_dev` entries, derives IDs including a GVP quirk, assigns names/resources/DMA masks, requests parent resources, and then registers each child device. It marks memory-list Zorro II regions as available, then clears chunks already used by system memory.

## Dependencies
Depends on Amiga setup/hardware globals, platform driver probing, Linux device/resource APIs, DMA masks, bitmaps, and `zorro_bus_type` from `zorro-driver.c`.

## Integration points
This is the producer of the `zorro_autocon` array consumed by procfs, sysfs, and Zorro drivers. It also exports `zorro_find_device` for direct lookup users and `zorro_unused_z2ram` for Zorro II RAM consumers.

## Risks
Resource collisions are tolerated for memory-list devices but reported otherwise. The flexible bus allocation owns the device array lifetime. The Zorro II RAM bitmap is a legacy allocator signal and not full resource management, as noted by the FIXME.

## Test/build signals
Build signal is `CONFIG_ZORRO`. Runtime signals include boot probe logs, registered `amiga-zorro` platform devices, child devices on the Zorro bus, resource reservations, and correct Zorro II RAM bitmap state.
