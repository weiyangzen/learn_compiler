# Research: sources/linux/drivers/mcb/mcb-core.c

## Purpose
This file implements the MEN Chameleon Bus core. It registers the Linux `mcb` bus type, handles driver matching/probing/removal, manages MCB bus and child-device lifetimes, and exports resource helpers for MCB client drivers.

## Important APIs/Data Structures
Important exported APIs include `__mcb_register_driver()`, `mcb_unregister_driver()`, `mcb_alloc_bus()`, `mcb_release_bus()`, `mcb_alloc_dev()`, `mcb_device_register()`, `mcb_get_resource()`, `mcb_request_mem()`, `mcb_release_mem()`, and `mcb_get_irq()`. The file relies on public `struct mcb_bus`, `struct mcb_device`, `struct mcb_driver`, and `struct mcb_device_id` definitions from `<linux/mcb.h>`.

## Control Flow
`fs_initcall(mcb_init)` registers `mcb_bus_type`. Carrier drivers allocate a bus, parse hardware into `mcb_device` objects, register devices, then call `mcb_bus_add_devices()` to attach matching drivers. Match compares `mcb_device_id.device` with the parsed Chameleon device ID. Probe pins the carrier module while the child driver is bound; remove releases that module reference and the device reference.

## Dependencies
The file uses the driver core, IDA bus numbering, sysfs attributes, module reference counting, and resource management APIs. It exports symbols in namespace `MCB`.

## Integration Points
Carrier drivers call bus/device allocation and release helpers. MCB function drivers register `struct mcb_driver` instances and use resource/IRQ helpers after probing. Sysfs exposes carrier metadata: `revision`, `model`, `minor`, and `name`.

## Risks
`mcb_devices_unregister()` iterates over the whole `mcb` bus type without filtering by the released carrier bus in this local code, so multi-bus scenarios need review. Probe assumes `mdev->dev.parent->driver->owner` exists. Carrier module pinning prevents unload while child devices are bound.

## Test/Build Signals
Successful boot/module load should register `/sys/bus/mcb`. Carrier probing should create `mcb:<nr>` carrier devices and named children like `mcb0-16zNNN-inst:group:var`. Module namespace imports in carriers verify exported symbol wiring.
