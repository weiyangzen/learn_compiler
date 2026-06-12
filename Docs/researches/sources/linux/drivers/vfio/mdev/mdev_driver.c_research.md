# Research: sources/linux/drivers/vfio/mdev/mdev_driver.c

## Purpose
This file defines the mdev bus type and exports driver registration helpers for mediated device drivers.

## Important APIs and Data Structures
The main object is `const struct bus_type mdev_bus_type`. Exported functions are `mdev_register_driver()` and `mdev_unregister_driver()`.

## Control Flow
The bus probe/remove callbacks translate generic `struct device` objects to `struct mdev_device` and call optional mdev driver callbacks. The match callback always returns zero, so automatic matching is disabled. Registration validates `device_api`, assigns the bus to the embedded driver, and calls `driver_register()`.

## Dependencies
It depends on the Linux device/driver model, `linux/mdev.h`, and private declarations from `mdev_private.h`.

## Integration Points
`mdev_core.c` registers the bus during init and explicitly attaches the selected parent driver to newly created mdev devices. Provider-specific mdev drivers use the exported register/unregister functions.

## Risks
Because matching is never automatic, creation must call `device_driver_attach()` with the intended driver. Drivers missing `device_api` are rejected to keep sysfs/API reporting valid.

## Test and Build Signals
Signals include successful bus registration from mdev core, driver registration rejection without `device_api`, explicit probe/remove callback invocation, and no automatic matches from generic bus scanning.
