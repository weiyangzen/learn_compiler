# Research: sources/linux/drivers/net/phy/phylib-internal.h

## Purpose
`phylib-internal.h` is the small private coordination header for phylib implementation files. It exposes symbols that are shared inside `drivers/net/phy` but are not part of the broader public PHY driver API.

## Important APIs/Data Structures
- Forward declarations for `struct mdio_device` and `struct phy_device`.
- External MDIO infrastructure declarations: `mdio_bus_type` and `mdio_bus_class`.
- Internal PHY helpers: `phy_supported_speeds()`, `of_set_phy_supported()`, `of_set_phy_eee_broken()`, `of_set_phy_timing_role()`, `phy_speed_down_core()`, and `phy_check_downshift()`.
- MDIO registration hooks: `mdiobus_register_device()` and `mdiobus_unregister_device()`.
- Clause 45 EEE advertisement helper: `genphy_c45_read_eee_adv()`.

## Control Flow
This header has no runtime control flow. Its role is to make selected implementation functions visible across compilation units without adding them to the installed/public PHY headers.

## Dependencies
- Consumers must include kernel PHY/MDIO definitions elsewhere when they need complete type definitions.
- The declarations correspond to functions implemented in `phy.c`, `phy-core.c`, `phy_device.c`, MDIO bus code, and Clause 45 support files.

## Integration Points
- `phy-core.c` includes it for internal declarations and MDIO class/bus coordination.
- `phy.c` includes it for capability and OF helpers shared with the state machine and ethtool paths.
- `phy_device.c` includes it to register MDIO bus devices and read EEE advertisements.
- `phy_led_triggers.c` uses `phy_supported_speeds()` for trigger creation.

## Risks
- Adding declarations here expands private cross-file coupling; public driver-facing helpers should live in public headers instead.
- Signature drift between declarations and definitions will surface as compile errors across phylib.
- Because this is private, out-of-tree users depending on it would be fragile.

## Test/Build Signals
- Primary signal is compilation of phylib translation units that include this header.
- Link-time failures would reveal missing definitions for declared internal symbols.
- No runtime tests target this file directly; coverage comes through state machine, device probe, LED trigger, and MDIO registration tests.
