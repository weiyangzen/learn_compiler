# Research: sources/linux/drivers/nubus/bus.c

## Purpose
This file implements the Linux device-model bus layer for NuBus. It provides a `nubus` bus type, driver registration helpers, device registration for discovered NuBus boards, device release cleanup, and a procfs summary callback.

## Important APIs/data structures
The file defines `nubus_bus_type` with `.name = "nubus"`, `.probe = nubus_device_probe`, and `.remove = nubus_device_remove`. Public APIs are `nubus_driver_register()`, `nubus_driver_unregister()`, `nubus_device_register()`, and `nubus_proc_show()`. Conversion macros map generic `struct device` and `struct device_driver` to `struct nubus_board` and `struct nubus_driver`.

## Control flow
`postcore_initcall(nubus_bus_register)` registers the NuBus bus type early. NuBus board discovery later calls `nubus_device_register()`, which sets parent, release callback, bus pointer, device name `slot.%X`, a 32-bit DMA mask, and registers the device. When a NuBus driver binds, `nubus_device_probe()` calls the driver's optional `probe()` with the board; remove similarly calls optional `remove()`.

On final device release, `nubus_device_release()` deletes and frees all functional resources belonging to the board from the global `nubus_func_rsrcs` list, then frees the board.

## Dependencies
The file depends on `<linux/nubus.h>` for board/driver/resource structures and on the global `nubus_func_rsrcs` list defined in `nubus.c`. It also uses the driver core, DMA mask helpers, lists, seq_file, and slab allocation.

## Integration points
NuBus scanner code calls `nubus_device_register()` after parsing a board. NuBus client drivers call `nubus_driver_register()` and `nubus_driver_unregister()`. `proc.c` calls `nubus_proc_show()` to list devices in `/proc/nubus`.

## Risks
There is no custom `.match` callback in `nubus_bus_type`, so binding behavior depends on generic driver-core matching mechanisms and driver naming. Resource cleanup depends on each functional resource having the correct `board` pointer. DMA mask setup assumes 32-bit addressing is appropriate for NuBus devices.

## Test/build signals
Build signals come from `drivers/nubus/Makefile` including `bus.o`. Runtime signals include successful `bus_register(&nubus_bus_type)`, registered devices named `slot.X`, driver probe/remove calls, and `/proc/nubus` listing slot names when procfs is enabled.
