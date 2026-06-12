# Research: sources/linux/include/linux/sh_eth.h

## Purpose
`sh_eth.h` defines platform data for the SuperH Ethernet driver. It supplies PHY addressing, PHY interrupt, interface mode, optional MDIO gate control, MAC address, and link polarity/availability flags.

## Important APIs/data structures
- `struct sh_eth_plat_data` contains `phy`, `phy_irq`, `phy_interface`, `set_mdio_gate`, `mac_addr[ETH_ALEN]`, `no_ether_link`, and `ether_link_active_low`.
- `set_mdio_gate(void *addr)` is a platform callback hook for enabling or selecting MDIO access.

## Control flow
The driver consumes `sh_eth_plat_data` during device setup to configure PHY discovery/attachment, MDIO access, MAC address, and link handling. If `set_mdio_gate` is supplied, MDIO operations can call into platform code to open or control the MDIO path.

## Dependencies
The header includes `linux/phy.h` for `phy_interface_t` and `linux/if_ether.h` for `ETH_ALEN`.

## Integration points
It bridges SuperH platform/device setup with the Ethernet MAC driver and PHY subsystem. The link flags influence whether the driver expects an external link signal and how it interprets active-low link state.

## Risks
Wrong PHY address, IRQ, or interface mode prevents link establishment. Incorrect MAC address provisioning affects networking identity. Misconfigured link polarity can invert carrier detection. The MDIO gate callback is opaque and must match platform-specific register semantics.

## Test/build signals
Build coverage comes from SH Ethernet platform users. Runtime signals include MDIO reads/writes, PHY attach, link up/down reporting, MAC address assignment, operation with and without `no_ether_link`, and correct behavior for active-low link hardware.
