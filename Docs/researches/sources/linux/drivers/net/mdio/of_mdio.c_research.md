# Research: sources/linux/drivers/net/mdio/of_mdio.c

## Purpose
OpenFirmware/device-tree helpers for MDIO and PHY integration. The file registers MDIO buses and child PHY or MDIO devices from DT, connects netdevices to PHYs, and supports fixed-link bindings.

## Important APIs/Data Structures
Exported entry points include `__of_mdiobus_register()`, `of_mdiobus_phy_device_register()`, `of_mdiobus_child_is_phy()`, `of_mdio_find_device()`, `of_phy_find_device()`, `of_phy_connect()`, `of_phy_get_and_connect()`, `of_phy_is_fixed_link()`, `of_phy_register_fixed_link()`, and `of_phy_deregister_fixed_link()`. It works with `struct mii_bus`, `struct phy_device`, `struct mdio_device`, `struct device_node`, and `struct fixed_phy_status`.

## Control Flow
`__of_mdiobus_register()` rejects disabled bus nodes, masks auto-probing, stores the OF fwnode on the bus device, reads bus-level reset delays, registers the bus, then parses available child nodes. Child parsing handles nested `ethernet-phy-package` nodes, obtains each `reg` address, classifies the child as a PHY or generic MDIO device, and registers the proper object. If a child lacks a valid address, it can trigger a later scan over all PHY addresses. PHY connection helpers find the device by node, set flags, call `phy_connect_direct()`, and balance references. Fixed-link helpers detect new subnode, old array property, or managed in-band mode and register/unregister fixed PHYs.

## Dependencies
The file depends on OF core, fwnode MDIO helpers, phylib, fixed PHY support, netdevice linkage, IRQ/OF support, and firmware property parsing. It delegates low-level PHY ID parsing and several registration paths to `fwnode_mdio.c`.

## Integration Points
MDIO controller drivers call `of_mdiobus_register()` or `__of_mdiobus_register()` after filling bus callbacks. Ethernet MAC drivers use `of_phy_get_and_connect()` or `of_phy_connect()` to attach their `net_device` to DT-described PHYs. Fixed-link registration bridges DT fixed-link descriptions into phylib fixed PHY devices.

## Risks
Compatibility classification has legacy behavior: a whitelist treats some explicit compatible strings as PHYs and warns. Children without valid `reg` can cause noisy address scans and ambiguous matching. Fixed-link handling must support old and new bindings, so invalid or mixed bindings return different errors. Device references returned by find/connect helpers must be released by callers through documented phylib cleanup.

## Test/Build Signals
Build signals include exported OF MDIO symbols used by many MDIO and Ethernet drivers. Runtime signals include registered PHY or MDIO devices under a bus, warnings for whitelisted PHY compatible strings, `scan phy ...` logs for missing `reg`, errors for missing devices at fixed addresses, successful fixed-link registration, and bus unregister cleanup when child parsing fails.
