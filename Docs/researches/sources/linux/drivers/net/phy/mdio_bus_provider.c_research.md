# Research: sources/linux/drivers/net/phy/mdio_bus_provider.c

## Purpose

This file implements MDIO bus-provider infrastructure: the `mdio_bus_type`, bus allocation/freeing, sysfs statistics exposure, device matching/uevents, automatic Clause 22 and Clause 45 PHY scanning, firmware-node association, bus registration/unregistration, and bus lookup helpers.

## Important APIs and Data Structures

- `const struct bus_type mdio_bus_type` names the bus `"mdio_bus"`, installs statistics attribute groups, and provides match and uevent callbacks.
- `mdiobus_alloc_size()` allocates `struct mii_bus`, optional private storage, default polling IRQ values, and per-address stats synchronization.
- `__mdiobus_register()` validates a bus, registers its device, initializes locks, handles optional bus-level reset GPIO/reset callback, scans for PHYs, and marks the bus registered.
- `mdiobus_unregister()` removes every mapped MDIO device, asserts bus reset GPIO when present, and deletes the bus device.
- `mdiobus_free()` releases an allocated or unregistered bus according to the state machine.
- `mdiobus_scan_c22()` and the internal Clause 45 scan path call `get_phy_device()` and `phy_device_register()`.
- `mdio_find_bus()` and `of_mdio_find_bus()` locate registered buses by name or firmware node.

## Control Flow

Allocation starts with `mdiobus_alloc_size()`, which zeroes the bus, sets `MDIOBUS_ALLOCATED`, aligns optional private data, initializes all `bus->irq[]` entries to `PHY_POLL`, and initializes `bus->stats[]` sequence counters.

Registration in `__mdiobus_register()` checks that read/write callbacks are provided in valid pairs and that at least one Clause 22 or Clause 45 access method exists. It sets device metadata, handles firmware-node references, registers the bus device, initializes locks, asserts/deasserts optional reset GPIO, calls an optional bus reset hook, scans Clause 22 addresses when supported, optionally scans Clause 45 addresses, then transitions the bus to `MDIOBUS_REGISTERED`.

Clause 22 scanning loops over unmasked addresses and calls `mdiobus_scan_c22()`. Clause 45 scanning skips addresses already populated by Clause 22. `mdiobus_prevent_c45_scan()` suppresses Clause 45 scanning when detected Clause 22 PHY OUIs are known to react badly to Clause 45 cycles. Firmware-node linking is attempted for auto-probed PHYs so device-tree or software-node properties can still attach to devices found by scan.

Unregistration checks the registered state, marks the bus unregistered, removes and frees every mapped MDIO device, asserts the bus reset GPIO if present, and deletes the bus device. Freeing either directly `kfree()`s never-registered buses or drops the final device reference for unregistered buses.

## Dependencies

The file depends on driver-core bus/device APIs, phylib scanning and registration helpers, firmware node and Open Firmware MDIO support when enabled, GPIO reset handling, mutexes, and MDIO statistics definitions. It relies on `mdio_device.c` for device registration/removal callbacks and on PHY creation helpers for scan results.

## Integration Points

- MDIO controller drivers allocate a bus, set access callbacks and metadata, then call `mdiobus_register()` or `__mdiobus_register()`.
- OF-aware callers use the OF registration path outside this file, while this file links auto-probed devices back to OF child nodes when possible.
- PHY drivers bind after scanned devices are registered on `mdio_bus_type`.
- Sysfs statistics and uevents provide visibility to user space and module autoloading.
- Bus reset GPIO properties and bus reset callbacks integrate board-level reset sequencing into registration.

## Risks

- Bus callback validation is strict: Clause 22 and Clause 45 read/write callbacks must be supplied as pairs.
- Error handling during registration must remove and free every scanned device; new scan-time allocations need to fit that cleanup model.
- Some Clause 22 PHYs malfunction on Clause 45 transactions, so changes to `mdiobus_prevent_c45_scan()` can introduce hardware regressions.
- Bus state transitions are enforced by warnings. Freeing a registered bus or unregistering a nonregistered bus is a lifecycle bug.
- Firmware-node reference ownership is delicate: the bus takes and later drops references based on allocation/registration state.

## Test and Build Signals

Build signals include exported `mdiobus_*` symbols and successful compilation with and without OF MDIO support. Runtime signals include bus device creation under the MDIO bus type, correct PHY discovery respecting `phy_mask`, stable sysfs statistics, no lockdep or state-machine warnings during register/unregister/free, correct reset GPIO timing, and successful bus lookup through `mdio_find_bus()` or `of_mdio_find_bus()`.
