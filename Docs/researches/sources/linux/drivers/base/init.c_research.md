# Research: sources/linux/drivers/base/init.c

## Purpose
`init.c` orchestrates initialization of the driver model and related core subsystems during early boot.

## Important APIs/Data Structures
The sole entry point is `driver_init()`. It does not define local data structures; its role is ordering.

## Control Flow
`driver_init()` initializes backing-device info, devtmpfs, devices, buses, classes, firmware, and hypervisor roots first. After those base pieces exist, it initializes the faux bus, OF/software nodes, platform and auxiliary buses, memory and node devices, CPU devices, and container devices. The comments explicitly distinguish the "core pieces" from later core-adjacent pieces that depend on the first group.

## Dependencies
This file depends on many other driver-core and topology initializers: `devtmpfs_init()`, `devices_init()`, `buses_init()`, `classes_init()`, `firmware_init()`, `hypervisor_init()`, `faux_bus_init()`, `platform_bus_init()`, `cpu_dev_init()`, and others.

## Integration Points
`init/main.c` calls `driver_init()` as part of early kernel bringup. The ordering here is the integration point: nearly every base subsystem in this directory assumes something before it in this sequence has already run.

## Risks
Ordering is the main hazard. Reordering calls can break implicit dependencies, such as needing sysfs roots before buses or needing the base driver core before registering CPU or faux devices. Failures in early initializers can cascade widely because later pieces assume success.

## Test/Build Signals
Successful boot-time registration of `/dev`, bus/class hierarchies, `/sys/firmware`, `/sys/hypervisor`, CPU devices, and other system-device trees is the primary signal. Build coverage depends on the referenced subsystems being present for the current architecture and configuration.
