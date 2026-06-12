# Research: sources/linux/drivers/pps/generators/pps_gen.c

## Purpose
This file implements the PPS generator core. It registers the `pps-gen` class, allocates character devices, exposes ioctl/poll/fasync control to userspace, and provides exported registration/event APIs for generator drivers.

## Important APIs/Data Structures
The exported APIs are `pps_gen_register_source()`, `pps_gen_unregister_source()`, and `pps_gen_event()`. `struct pps_gen_device` instances store the generator source info, cdev, wait queue, spinlock, enabled state, sequence, event, and async queue. `pps_gen_cdev_ioctl()` handles `PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, and `PPS_GEN_FETCHEVENT`. `pps_gen_ida` assigns minor numbers up to `PPS_GEN_MAX_SOURCES`.

## Control Flow
Subsystem init registers the `pps-gen` class and allocates a character-device range. A generator driver calls `pps_gen_register_source()`, which allocates state, initializes synchronization, allocates an ID, adds a cdev, and creates a device named `pps-genN`. Userspace can enable or disable generation through ioctl or sysfs, query whether system clock time is used, and block waiting for generator events. `pps_gen_event()` records the latest event, increments sequence and last-event counters, wakes waiters, and sends fasync notification. Unregister destroys the device; device release removes the cdev, frees the ID, device object, and generator state.

## Dependencies
The file depends on character devices, device classes, IDA allocation, wait queues, poll/fasync, user-copy helpers, PPS generator UAPI/kernel headers, and generator callbacks supplied by concrete drivers.

## Integration Points
Concrete generator drivers such as dummy and TIO register through the exported API. Userspace integrates through `/dev/pps-genN`, ioctls, poll, SIGIO, and sysfs groups provided by `generators/sysfs.c`.

## Risks
`PPS_GEN_SETENABLE` and sysfs enable paths both call the generator callback and then update `pps_gen->enabled`, so drivers that also update the flag must remain consistent. `PPS_GEN_FETCHEVENT` blocks indefinitely with no timeout path. Device destruction frees both `dev` and `pps_gen`, so driver unregister ordering must avoid using the generator after `device_destroy()`.

## Test/Build Signals
Build output is `pps_gen_core`. Runtime signals include a registered `pps-gen` class, allocated `/dev/pps-genN` devices for registered generators, working enable ioctls/sysfs writes, and event sequence increments visible via `PPS_GEN_FETCHEVENT`.
