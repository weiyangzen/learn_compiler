# Research: sources/linux/drivers/staging/vme_user/vme.c

## Purpose
`vme.c` is the generic VME bridge framework. It registers the `vme` bus type, manages bridge numbering, creates `struct vme_dev` instances for VME drivers on registered bridges, and exposes exported helper APIs for master windows, slave windows, DMA engines, interrupt vectors, location monitors, slot/bus lookup, coherent allocation, and bus error tracking. It deliberately keeps hardware-specific register programming behind callbacks stored in `struct vme_bridge`.

## Important APIs/data structures
The public API is the set of `EXPORT_SYMBOL()` functions declared by `vme.h`: `vme_master_request/set/get/read/write/rmw/mmap_prepare/free()`, matching slave helpers, DMA list helpers, IRQ helpers, LM helpers, and bridge/driver registration. Internally, `find_bridge()` maps a generic `struct vme_resource` to the owning bridge resource. `vme_bus_numbers`, `vme_bus_list`, and `vme_buses_lock` serialize bridge enumeration. `struct vme_error_handler` ranges are kept per bridge and updated by `vme_bus_error_handler()`.

## Control flow
Bridge drivers call `vme_init_bridge()` and `vme_register_bridge()`. VME client drivers call `vme_register_driver()`, which registers a generic driver and instantiates up to `ndevs` synthetic `struct vme_dev` devices on every registered bridge. The bus `.match` checks that the device was created for the driver and optionally calls `vme_driver.match`; `.probe` and `.remove` then dispatch to the VME driver's callbacks. Resource requests scan the bridge resource lists for unlocked compatible resources, mark one locked, and return a lightweight `struct vme_resource` wrapper. Set/get/read/write/DMA/IRQ/LM operations validate resource type and attributes before delegating to bridge callbacks.

## Dependencies
This file depends on kernel driver-core, list, mutex, spinlock, DMA, mmap, and resource helpers. It includes only `vme.h` and `vme_bridge.h` from this subsystem. Bridge-specific functions are expected to be supplied by files such as `vme_fake.c` or `vme_tsi148.c`.

## Integration points
The file integrates upward with VME client drivers such as `vme_user.c` through exported APIs and the `vme_bus_type`. It integrates downward with bridge providers through `struct vme_bridge` callback fields for master/slave/DMA/IRQ/LM/slot/coherent allocation operations. It also provides error handler registration used by TSI148 read/write error checking.

## Risks
Many checks assume callers pass valid non-NULL resources; `find_bridge()` can return NULL for malformed types, and several callers dereference the bridge afterward. IRQ `statid` is used as an array index without explicit bounds checking against `VME_NUM_STATUSID`. DMA route attribute validation is marked incomplete. Resource locking is per resource, while bridge list lifetime is protected by the global bus lock only in registration paths, so misuse by clients during teardown could be hazardous.

## Test/build signals
Compile coverage requires the VME staging objects to include this core before bridge/client modules. Runtime signals are successful `bus_register("vme")`, `vme_register_bridge()` returning zero, successful VME driver probing, and resource operation return codes. Error paths emit `dev_err()`/`dev_warn()` messages for invalid attributes, unsupported callbacks, out-of-range windows, busy DMA lists, and unhandled VME bus errors.
