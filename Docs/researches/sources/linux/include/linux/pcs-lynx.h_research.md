# Research: sources/linux/include/linux/pcs-lynx.h

## Purpose
Declares creation and destruction helpers for the NXP Lynx Ethernet PCS implementation used through phylink.

## Important APIs/Data Structures
The public APIs are `lynx_pcs_create_mdiodev(struct mii_bus *bus, int addr)`, `lynx_pcs_create_fwnode(struct fwnode_handle *node)`, and `lynx_pcs_destroy(struct phylink_pcs *pcs)`. The returned object is exposed as `struct phylink_pcs`, keeping the concrete Lynx PCS implementation private.

## Control Flow
A MAC or platform driver creates a PCS either from an MDIO bus/address pair or from a firmware node. The returned `phylink_pcs` is then supplied to phylink for link configuration and state management. During teardown the driver passes the same PCS pointer to `lynx_pcs_destroy`.

## Dependencies
Includes `linux/mdio.h` for `struct mii_bus` and `linux/phylink.h` for `struct phylink_pcs`. The firmware-node type is used in the function prototype through normal include availability.

## Integration Points
This header connects NXP Lynx PCS hardware support to Ethernet MAC drivers and the phylink subsystem. MDIO-backed and firmware-node-backed creation paths allow both direct bus addressing and firmware-described PCS discovery.

## Risks
Create/destroy ownership must be paired exactly; leaking or double-destroying the opaque PCS can corrupt phylink state. Callers must pass a valid MDIO bus/address or firmware node that resolves to compatible Lynx PCS hardware. Because only the opaque phylink interface is exposed, misuse is usually caught by runtime probe failures rather than type checks.

## Test/Build Signals
Build coverage should include drivers that create Lynx PCS objects through both MDIO and firmware-node paths. Runtime tests should verify successful creation, phylink attach/configuration, link mode negotiation, and clean destruction during probe failure and driver removal.
