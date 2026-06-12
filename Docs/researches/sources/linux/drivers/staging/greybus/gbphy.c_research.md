# Research: sources/linux/drivers/staging/greybus/gbphy.c

## Purpose
`gbphy.c` implements the Greybus Bridged-Phy bus. It turns each CPort in a `GREYBUS_CLASS_BRIDGED_PHY` bundle into a child `gbphy_device` so protocol drivers such as GPIO, I2C, and PWM can bind by CPort protocol id.

## Important APIs/Data Structures
- `struct gbphy_host` owns the parent bundle and list of child devices.
- Global `gbphy_id` assigns stable device ids.
- `gbphy_bus_type` defines bus match, probe, remove, and uevent behavior.
- `gb_gbphy_register_driver()` and `gb_gbphy_deregister_driver()` export driver registration to gbphy protocol drivers.
- `gb_gbphy_create_dev()` allocates/registers a child device for one CPort descriptor.

## Control Flow
Module init registers the `gbphy` bus, then registers a Greybus driver for bridged-phy bundles. Bundle probe allocates a host object, stores it as driver data, creates a `gbphy_device` for each CPort, and drops bundle runtime PM. Device matching compares the CPort protocol id with a driver's `gbphy_device_id` table. Device probe resumes the parent bundle, enables runtime PM on the child, calls the gbphy driver's probe, and autosuspends the bundle. Disconnect resumes the bundle, unregisters all child devices, and frees the host.

## Dependencies
- Greybus bundle and runtime PM helpers.
- Linux driver core bus/device APIs, IDA, sysfs attributes, module APIs.
- Public declarations in `gbphy.h`.

## Integration Points
- `gpio.c`, `i2c.c`, and `pwm.c` register `gbphy_driver` instances that bind to child protocol ids.
- Uevents include bus, module, interface, Greybus IDs, bundle id/class, gbphy id, and protocol id for userspace matching.
- Child devices expose a read-only `protocol_id` sysfs attribute.

## Risks
- Probe creates devices for every CPort in the bundle; a later creation failure calls disconnect to tear down already-created devices.
- Runtime PM expectations are split: gbphy core sets up child PM, but child drivers must drop their probe-held reference if they support runtime PM.
- Matching is protocol-id-only, so two CPorts with the same protocol become separate devices for the same driver.

## Test/Build Signals
- Build requires `gbphy.h` and exported symbols to resolve for gbphy protocol drivers.
- Runtime validation should cover bundle with zero CPorts, multiple CPorts, child probe failure, uevent contents, sysfs `protocol_id`, and runtime PM reference behavior.
