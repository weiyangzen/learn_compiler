# Research: sources/linux/drivers/platform/x86/dell/dell_rbu.c

## Purpose
This driver exposes Dell Remote BIOS Update image storage through sysfs so firmware-loading workflows can stage BIOS images in either contiguous mono mode or packetized mode for BIOS consumption.

## Important APIs/data structures
Global `rbu_data` stores spinlock-protected image buffers, packet metadata, packet size, read counters, and entry state. `struct packet_data` links individual packet allocations. Sysfs binary attributes are `data`, `image_type`, and `packet_size`.

## Control flow
Module init registers a platform device named `dell_rbu` and creates the sysfs group. Writing `image_type` selects `mono`, `packet`, or triggers `init` firmware request setup. Firmware callback stores data either by reallocating a DMA32 contiguous buffer for mono mode or splitting firmware into uncached page packets above `allocation_floor` for packet mode. Reads from `data` return the current mono buffer or packet list. Exit zeros and frees all staged buffers, removes sysfs, and unregisters the platform device.

## Dependencies
It depends on platform devices, sysfs bin attributes, firmware loading, page allocation, `set_memory_uc()/set_memory_wb()`, physical address checks, spinlocks, and linked lists.

## Integration points
User space interacts through `/sys/devices/platform/dell_rbu/` binary attributes and the firmware loader name `"dell_rbu"`. BIOS later scans staged memory according to the selected mode.

## Risks
This code manages firmware image memory manually and must zero stale image data on free. Packet allocation temporarily drops the spinlock and rejects physical pages below the floor. In this local source, `read_packet_data()` contains a duplicate `size_t bytes_left;` declaration, which would cause a C build error unless resolved elsewhere.

## Test/build signals
Build should compile cleanly with no duplicate declaration errors. Runtime signals are sysfs group creation, successful firmware callback after `init`, readable `data`, valid packet-size configuration before packet mode, and no leaked uncached pages after cleanup.
