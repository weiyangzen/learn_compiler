# Research: sources/linux/drivers/net/pcs/pcs-lynx.c

## Purpose
This file implements an NXP Lynx PCS phylink helper backed by an MDIO device.

## Important APIs/Data Structures
- `struct lynx_pcs` wraps `struct phylink_pcs` and an `mdio_device`.
- `lynx_pcs_phylink_ops` implements in-band capability reporting, state readout, PCS configuration, AN restart, and link-up handling.
- Exported constructors are `lynx_pcs_create_mdiodev()` and `lynx_pcs_create_fwnode()`.
- `lynx_pcs_destroy()` releases the MDIO reference and frees the wrapper.

## Control Flow
Creation allocates a wrapper, gets an MDIO device reference, installs phylink ops, enables polling, and marks supported interfaces. Configuration selects Clause 22 PCS setup for SGMII/QSGMII/1000BASE-X/2500BASE-X, writes link timers, configures IF_MODE, or writes USXGMII advertisement for USXGMII-like modes. State readout delegates to C22, C45, or USXGMII decoding depending on interface. Link-up forces speed/duplex only when SGMII/QSGMII are not using in-band negotiation.

## Dependencies
It depends on MDIO, phylink, firmware-node device lookup, and the public `linux/pcs-lynx.h` API.

## Integration Points
MAC drivers can instantiate this PCS by MDIO bus/address or fwnode and then pass the returned `phylink_pcs` to phylink.

## Risks
USXGMII currently requires in-band negotiation; callers requesting disabled in-band mode get `-EOPNOTSUPP`. MDIO reference ownership is subtle: constructors drop the temporary reference after the wrapper holds its own reference.

## Test/Build Signals
Signals include constructor/destroy reference correctness, supported-interface bitmaps, SGMII/QSGMII forced link-up programming, 1000BASE-X/2500BASE-X configuration, USXGMII state decoding, and MDIO errors propagating to phylink.
