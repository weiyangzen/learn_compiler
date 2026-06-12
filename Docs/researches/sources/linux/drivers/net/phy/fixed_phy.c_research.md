# Research: sources/linux/drivers/net/phy/fixed_phy.c

## Purpose
`fixed_phy.c` implements an emulated MDIO bus for fixed PHYs. It lets drivers register pseudo PHY devices with fixed link parameters, then serves synthetic MII register reads using `swphy` rather than real hardware.

## Important APIs and Data Structures
- `struct fixed_phy` stores the registered `phy_device`, fixed status, and an optional `link_update` callback supplied by a network driver.
- `fixed_phy_ids` and `fmb_fixed_phys[NUM_FP]` track up to eight emulated PHY addresses.
- `fmb_mii_bus` is the singleton fixed MDIO bus named `fixed-0`.
- Exported APIs:
  - `fixed_phy_change_carrier()` updates the stored link state for an attached fixed PHY.
  - `fixed_phy_set_link_update()` installs a dynamic status updater.
  - `fixed_phy_register()` creates and registers a pseudo fixed PHY.
  - `fixed_phy_register_100fd()` registers a common 100/full fixed PHY.
  - `fixed_phy_unregister()` removes and frees a registered pseudo PHY.

## Control Flow
- Module init allocates an MDIO bus, assigns read/write callbacks, masks all real PHY addresses, and registers the bus.
- Registration validates the requested `fixed_phy_status` through `swphy_validate_state()`, defers if the fixed bus is not ready, allocates a free bitmap address, copies the status, forces link initially true, creates a `phy_device` with `get_phy_device()`, marks it as `is_pseudo_fixed_link`, attaches the OF node, and registers the device.
- Synthetic MDIO reads call any installed `link_update()` callback first, then call `swphy_read_reg()` to convert `fixed_phy_status` into MII register contents.
- MDIO writes are accepted as no-ops.
- Unregister removes the phy device, releases its OF node, clears the bitmap slot, and frees the device.

## Dependencies
- Phylib MDIO bus and PHY device registration APIs.
- `swphy.h` for software PHY register emulation and fixed-state validation.
- OF node reference management for fixed-link nodes.
- Netdevice integration through `dev->phydev` and optional carrier/link update callbacks.

## Integration Points
- Used by MAC drivers and fixed-link device-tree descriptions that need a phylib `phy_device` without real MDIO hardware.
- `link_update` lets a MAC or platform driver dynamically update carrier, speed, duplex, or pause fields before each MDIO read.
- Exported symbols are consumed by other kernel networking code rather than by hardware-specific PHY drivers.

## Risks
- Capacity is hard-limited to `NUM_FP` eight fixed PHYs.
- Global arrays and bitmap mean all users share one address space on one synthetic bus.
- `fixed_phy_register()` forces `status.link = true`, so callers needing initial link down must adjust later through exported APIs or link update.
- `fixed_mdio_write()` ignores writes, so callers expecting BMCR writes to affect state will not see that behavior.
- Correct OF node reference balancing depends on all error paths and unregister paths being preserved.

## Test and Build Signals
- Build requires `swphy` support and phylib.
- Runtime signals include module init creating `fixed-0`, registration returning a pseudo PHY, synthetic MII reads reflecting fixed state, `fixed_phy_change_carrier()` toggling link, `link_update()` being called before reads, and clean unregister/module exit without leaked OF node references.
