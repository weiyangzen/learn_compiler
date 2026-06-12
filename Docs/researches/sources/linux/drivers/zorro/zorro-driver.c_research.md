# Research: sources/linux/drivers/zorro/zorro-driver.c

## Purpose
Connects Zorro devices and drivers to the Linux driver core.

## Important APIs/data structures
Key APIs/data are `zorro_match_device`, `zorro_register_driver`, `zorro_unregister_driver`, `zorro_bus_match`, `zorro_uevent`, and exported `zorro_bus_type`. Driver callbacks are `probe` and `remove` from `struct zorro_driver`; matching uses `struct zorro_device_id` and `ZORRO_WILDCARD`.

## Control flow
Bus registration happens at `postcore_initcall`. When a driver binds, the bus match callback compares the device ID table to the `struct zorro_dev` ID. Probe redoes the match, calls the driver probe with the matched ID, and normalizes nonnegative returns to success. Uevents publish ID, slot name/address, and modalias.

## Dependencies
Depends on the Linux driver core, module exports, Zorro public headers, and sysfs attribute groups declared in `zorro.h`.

## Integration points
Used by Zorro device drivers through `zorro_register_driver`/`zorro_unregister_driver`, and by `zorro.c` when registering detected devices on `zorro_bus_type`.

## Risks
Drivers without ID tables never match. Probe return normalization hides positive statuses. Uevent formatting must stay consistent with module alias expectations or autoloading may fail.

## Test/build signals
Build signal is `CONFIG_ZORRO` compiling this object. Runtime signals include registered `/sys/bus/zorro`, modalias uevents, successful driver binding, and remove callback invocation on unbind.
