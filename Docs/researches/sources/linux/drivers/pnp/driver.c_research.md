# Research: sources/linux/drivers/pnp/driver.c

## Purpose
This file implements PNP bus matching, driver registration, probe/remove/shutdown, suspend/resume handling, uevents, and PNP ID management.

## Important APIs/data structures
- `compare_pnp_id()` matches PNP IDs and supports wildcard `X` characters plus `ANYDEVS`.
- `pnp_device_attach()` and `pnp_device_detach()` transition device status between ready and attached under `pnp_lock`.
- `pnp_device_probe()` handles resource activation/disable policy before calling a driver's probe callback.
- `pnp_bus_type` defines the Linux bus with match, uevent, probe, remove, shutdown, PM ops, and device attribute groups.
- Public APIs include `pnp_register_driver()`, `pnp_unregister_driver()`, `dev_is_pnp()`, and `pnp_add_id()`.

## Control flow
The bus match callback compares a driver's ID table against the device's ID list. Probe attaches the PNP device, activates inactive devices unless the driver requests no resource changes, optionally disables active devices for drivers that want resources disabled, and then calls the driver probe. Remove calls the driver remove callback, disables active devices when allowed, and detaches the PNP status. Suspend calls generic PM callbacks, legacy PNP suspend callbacks, stops devices that can be restarted, and optionally invokes protocol suspend; resume reverses through protocol resume, start, generic PM resume, and driver resume.

## Dependencies
The file depends on the Linux driver core, PM core, PNP public structures, private resource manager APIs, and sysfs groups from `interface.c`.

## Integration points
All PNP drivers register through this bus. Module autoloading uses `MODALIAS=pnp:d<id>` uevents. Card drivers in `card.c` wrap themselves around this normal PNP driver registration path.

## Risks
Probe failure after `pnp_activate_dev()` does not explicitly undo activation before detaching, so driver flags and manager behavior matter. Resource-changing flags (`PNP_DRIVER_RES_DO_NOT_CHANGE`, `PNP_DRIVER_RES_DISABLE`) directly affect hardware state during probe/remove. Suspend/resume sequencing mixes generic device PM, PNP driver callbacks, and protocol callbacks; reordering can break legacy devices.

## Test/build signals
Signals include successful driver registration on bus `pnp`, correct modalias values for devices with multiple IDs, probe only for matching IDs, and suspend/resume tests showing devices stopped and restarted only when protocol capabilities allow.
