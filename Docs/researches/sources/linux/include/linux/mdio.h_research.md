# Research: sources/linux/include/linux/mdio.h

## Purpose
Provides generic MDIO and MII helper definitions for Ethernet PHY and PCS code. It declares MDIO device/driver structures, bus read/write APIs, Clause 45 helpers, ethtool link-mode conversion helpers, and module registration macros.

## Important APIs/Data Structures
- `struct mdio_device` represents an address on an MDIO bus with reset GPIO, bus pointer, address, flags, and device object.
- `struct mdio_driver` wraps a Linux driver with probe/remove callbacks and MDIO ID matching.
- Registration APIs include `mdio_device_create()`, `mdio_device_register()`, `mdio_driver_register()`, and their unregister/free counterparts.
- Bus access APIs include `mdiobus_read/write/modify`, nested variants, Clause 45 variants, and `__mdiobus_*` locked-low-level forms.
- `mdiodev_*` inline wrappers operate on `struct mdio_device`.
- Link-mode helpers translate between MDIO advertisement/status registers and ethtool linkmode bitmaps for EEE, 10GBASE-T, BASE-T1, and Clause 73.

## Control Flow
MDIO bus providers register buses elsewhere; this header lets devices and drivers bind to addresses. PHY/PCS drivers perform locked or unlocked register transactions through `mdiobus_*`, update linkmode bitmaps from hardware status, and register drivers using `mdio_module_driver()`.

## Dependencies
Depends on the Linux device model, module support, PHY/ethtool link-mode definitions, bit operations, and MII/MDIO register constants. It uses `struct mii_bus` from the MDIO core.

## Integration Points
Central integration point for Ethernet PHY drivers, PCS drivers, MDIO controller drivers, and ethtool advertisement handling. It also supports non-PHY MDIO devices through the generic `mdio_device` model.

## Risks
Locked `__mdiobus_*` helpers must only be used when the caller already owns the bus lock; misuse can race or deadlock. Clause 22 and Clause 45 addressing are distinct. Link-mode conversion helpers intentionally leave unrelated bits unchanged in some cases, so callers must initialize bitmaps correctly.

## Test/Build Signals
Build signals include PHY, PCS, and MDIO drivers compiling. Runtime validation should cover device registration, driver matching, bus locking/nested access, Clause 22/45 reads and writes, modify-changed return values, and link-mode conversion against known register values.
