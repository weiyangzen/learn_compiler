# Research: sources/linux/include/linux/phy_fixed.h

## Purpose
`phy_fixed.h` declares the fixed-link PHY interface for network devices that need a PHY-like object with static link characteristics rather than a discoverable MDIO PHY.

## Important APIs/Data Structures
- `struct fixed_phy_status` stores speed, duplex, link, pause, and asymmetric pause values.
- `fixed_phy_register()` registers a fixed PHY with an optional device tree node.
- `fixed_phy_register_100fd()` creates a common 100 Mbps full-duplex fixed PHY.
- `fixed_phy_unregister()` tears down a fixed PHY.
- `fixed_phy_change_carrier()` and `fixed_phy_set_link_update()` are available when `CONFIG_FIXED_PHY` is enabled.

## Control Flow
MAC or board code registers a fixed PHY with static status, attaches it as if it were a PHY device, optionally supplies carrier/update callbacks, and unregisters it when done. Disabled builds return `ERR_PTR(-ENODEV)` for registration and no-op unregister.

## Dependencies
The header uses `linux/types.h`, forward-declares `struct device_node` and `struct net_device`, and returns `struct phy_device *` from the Ethernet PHY framework.

## Integration Points
It integrates fixed-link device tree descriptions and MAC drivers with phylib/phylink code that expects a `struct phy_device`.

## Risks
The fixed status must match actual board wiring; incorrect speed/duplex/pause causes MAC misconfiguration. Disabled stubs require callers to handle error pointers. Link update callbacks must not violate expected network locking contexts.

## Test/Build Signals
Build coverage should include `CONFIG_FIXED_PHY` enabled and disabled. Runtime signals include fixed-link MAC carrier state, phylink fixed mode, and ethtool-reported speed/duplex matching the fixed status.
