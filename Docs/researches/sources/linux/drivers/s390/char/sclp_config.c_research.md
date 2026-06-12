# Research: sources/linux/drivers/s390/char/sclp_config.c

## Purpose
Handles SCLP configuration management events and provides an Open-for-Business sysfs event sender.

## Important APIs/Data Structures
Defines configuration management event buffers with qualifiers for CPU change, CPU capability change, and Open-for-Business. Work items `sclp_cpu_change_work` and `sclp_cpu_capability_work` defer hotplug and uevent work from SCLP callback context. Sysfs creates `/sys/firmware/ofb/event_data`.

## Control Flow
Init registers an SCLP listener for `EVTYP_CONFMGMDATA`, initializes work items, and creates the OFB kset/bin attribute. Incoming CPU-change events schedule CPU rescan; capability-change events refresh CPU MHz and send KOBJ_CHANGE for online CPU devices. Writes to the OFB bin attribute build an SCCB and send a synchronous Write Event Data request.

## Dependencies
Depends on SCLP core, CPU hotplug/rescan helpers, sysfs/ksets, workqueues, firmware kobject, and DMA page allocation.

## Integration Points
Connects firmware configuration events to Linux CPU hotplug and CPU device uevents. Userspace can send OFB payloads through firmware sysfs.

## Risks
OFB payload is capped at 64 bytes. Event callback only handles known qualifiers. Synchronous OFB sends serialize through a static mutex but depend on SCLP mask availability.

## Test/Build Signals
Signals include created `ofb/event_data`, successful SCLP registration, CPU rescan on qualifier 1, CPU KOBJ_CHANGE on qualifier 3, and OFB response code `0x0020`.
