# Research: sources/linux/include/linux/phy/ulpi_phy.h

## Purpose
`ulpi_phy.h` provides small helper routines for registering a generic PHY for a ULPI device and creating the lookup that binds it to the parent USB controller.

## Important APIs/Data Structures
- `ulpi_phy_create(struct ulpi *ulpi, const struct phy_ops *ops)` creates a PHY under `ulpi->dev` and adds a lookup named `"usb2-phy"` for the parent device.
- `ulpi_phy_destroy(struct ulpi *ulpi, struct phy *phy)` removes that lookup and destroys the PHY.

## Control Flow
Creation calls `phy_create()`, checks for an error pointer, then calls `phy_create_lookup()`. If lookup creation fails, it destroys the PHY and returns an error pointer. Destruction reverses the lookup and object creation steps.

## Dependencies
The header depends on `linux/phy/phy.h` and assumes `struct ulpi` provides a `dev` member with a parent device.

## Integration Points
It integrates ULPI bus devices with the generic PHY framework and USB controller lookup conventions, making the controller's `"usb2-phy"` connection resolve to the ULPI PHY.

## Risks
The lookup name and parent-device name are hardcoded conventions; mismatches with consumer connection IDs prevent lookup. Error paths must be preserved because leaking the lookup or PHY object can leave stale provider associations.

## Test/Build Signals
Build signals include ULPI PHY drivers using generic PHY support. Runtime signals include successful USB2 PHY lookup by parent controller and clean removal without stale lookups.
