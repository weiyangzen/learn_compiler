# Research: sources/linux/drivers/tc/tc.c

## Purpose
`tc.c` discovers TURBOchannel hardware slots and registers `struct tc_dev` devices. It obtains platform bus geometry, reserves slot resources, reads module ROM identity fields, configures DMA masks, discovers IRQs, and registers each found module with the driver core.

## Important APIs/data structures
The file owns a static `struct tc_bus tc_bus` named `"TURBOchannel"`. `tc_bus_add_devices()` scans slots, allocates `struct tc_dev`, fills firmware/vendor/name strings, memory resource ranges, DMA mask, parent/bus pointers, slot number, and IRQ data. `tc_init()` initializes the bus using platform helpers such as `tc_bus_get_info()`, `tc_get_speed()`, and `tc_device_get_irq()`.

## Control flow
At `subsys_initcall`, `tc_init()` fetches bus info, registers the TC bus device, logs revision/speed/parity when slot sizing is present, reserves normal and optional extended slot resources from `iomem_resource`, and calls `tc_bus_add_devices()`. Slot scanning maps each slot, first checks the old-card ROM offset pattern and then the new-card offset pattern, allocates a device on match, reads identity bytes at 4-byte strides, computes required device size, selects normal or extended slot address space, registers the device, and unmaps the slot.

## Dependencies
This file depends on TURBOchannel platform helpers and constants from `<linux/tc.h>`, MMIO mapping/read helpers, resource management, device registration, DMA masks, and architecture I/O support from `<asm/io.h>`.

## Integration points
Discovered devices are attached to `tc_bus_type` from `tc-driver.c`, allowing TC drivers to bind by vendor/name ID table. The file also publishes resources and DMA constraints used by bound TC drivers through `struct tc_dev`.

## Risks
`BUG_ON(!module)` makes ioremap failure fatal during early scan. `tc_init()` returns 0 even on several error paths, so failures may be logged but not propagated. Slot resource selection assumes module ROM size encoding and bus geometry are valid. Device registration failure calls `put_device()` after allocating and partially filling state.

## Test/build signals
Runtime signals include a `tc: TURBOchannel rev...` log, successful resource reservation, per-slot module identity logs, registered `tcX` devices, and subsequent driver binding through `tc_bus_type`. Absence of logs with `tc_bus.info.slot_size == 0` indicates no usable bus geometry.
