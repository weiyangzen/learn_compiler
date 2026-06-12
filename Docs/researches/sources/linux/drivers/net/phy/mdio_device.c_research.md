# Research: sources/linux/drivers/net/phy/mdio_device.c

## Purpose

This file implements lifecycle and driver binding for generic MDIO devices, including devices other than PHYs. It creates and frees `struct mdio_device`, registers/removes devices on an MDIO bus, manages per-device reset GPIO/reset-controller resources for PHY-flagged devices, and registers `struct mdio_driver` instances with the driver core.

## Important APIs and Data Structures

- `mdio_device_create()` allocates and initializes a `struct mdio_device`, sets parent/bus/release callbacks, assigns bus and address, initializes reset state, and names the device with the bus ID and address.
- `mdio_device_register()` maps the device into the bus and calls `device_add()`.
- `mdio_device_remove()` reverses registration through `device_del()` and `mdiobus_unregister_device()`.
- `mdiobus_register_device()` and `mdiobus_unregister_device()` maintain `bus->mdio_map[addr]` and initialize or release reset resources.
- `mdio_device_reset()` asserts or deasserts optional reset GPIO/reset-control resources with configured delays.
- `mdio_driver_register()` and `mdio_driver_unregister()` bind an `mdio_driver` to `mdio_bus_type` with probe/remove/shutdown wrappers.

## Control Flow

Creation initializes a device but does not publish it. Registration first calls `mdiobus_register_device()`, which rejects occupied addresses, obtains optional reset GPIO and reset-controller resources for PHY devices, asserts reset for PHY devices, and stores the device in `bus->mdio_map`. It then calls `device_add()`. If `device_add()` fails, the mapping is undone.

When a driver probes, `mdio_probe()` deasserts reset before invoking the driver's `.probe`. If `.probe` fails, reset is asserted again. Removal calls the driver's `.remove` when present and asserts reset afterward. Shutdown forwards to the driver's `.shutdown` callback without changing the mapping.

Reset registration reads optional firmware properties `reset-assert-us` and `reset-deassert-us`. `mdio_device_reset()` avoids redundant toggles by tracking `mdiodev->reset_state`, drives GPIO and reset-control resources, sleeps for the requested assert or deassert delay, and updates state.

## Dependencies

The file depends on the MDIO bus type exported by the bus provider, driver-core APIs, GPIO descriptor APIs, reset-controller APIs, firmware property reads, and phylib internal definitions. Reset resource initialization is only performed when `MDIO_DEVICE_FLAG_PHY` is set.

## Integration Points

- `mdio_bus_provider.c` uses these registration/removal paths for scanned PHY devices and bus cleanup.
- Non-PHY MDIO devices can be created and registered explicitly, then bound to `struct mdio_driver` callbacks.
- PHY reset handling integrates device-tree or firmware properties with GPIO and reset-controller resources.
- Driver registration connects MDIO class drivers to the common `mdio_bus_type`.

## Risks

- `mdiobus_register_device()` does not check address range itself in the shown logic; callers must provide a valid address for `bus->mdio_map`.
- Reset resources are acquired only for PHY-flagged devices. Non-PHY MDIO devices needing reset must manage it elsewhere.
- Failure paths must keep `bus->mdio_map` and driver-core state synchronized; adding new resource acquisition around `device_add()` needs matching cleanup.
- Probe failure asserts reset, so drivers must tolerate reset state transitions around failed bind attempts.

## Test and Build Signals

Build signals include exported symbols for generic MDIO device and driver lifecycle functions. Runtime validation includes creating an MDIO device at an unused address, detecting `-EBUSY` for duplicate address registration, successful reset GPIO/reset-controller assert/deassert delays, driver probe and remove callbacks firing in order, and `bus->mdio_map` returning to NULL after removal.
