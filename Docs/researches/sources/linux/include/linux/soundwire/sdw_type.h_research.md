# Research: sources/linux/include/linux/soundwire/sdw_type.h

## Purpose
This header exposes SoundWire bus and device type objects and provides driver registration helpers for SoundWire slave drivers.

## Important APIs/data structures
It declares `sdw_bus_type`, `sdw_slave_type`, and `sdw_master_type`. Helpers include `is_sdw_slave()`, `drv_to_sdw_driver()`, `sdw_register_driver()`, `__sdw_register_driver()`, `sdw_unregister_driver()`, `sdw_slave_uevent()`, and `module_sdw_driver()`.

## Control flow
Drivers define a `struct sdw_driver` and register it with `sdw_register_driver()` or `module_sdw_driver()`. The macro supplies `THIS_MODULE`, and unregister reverses driver registration. `is_sdw_slave()` checks a device's `type` pointer against `sdw_slave_type`.

## Dependencies
It relies on the SoundWire core structures declared elsewhere, the Linux driver model, module ownership, and container macros.

## Integration points
The header connects SoundWire slave drivers to the kernel driver core and module init/exit boilerplate.

## Risks
`is_sdw_slave()` assumes `dev->type` is initialized. `module_sdw_driver()` can only be used once per module and replaces explicit module init/exit logic.

## Test/build signals
Build signals include slave drivers registering through these helpers. Runtime signals include correct bus matching, uevent generation, and driver probe/remove callbacks.
