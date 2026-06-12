# Research: sources/linux/include/linux/mii.h

## Purpose
This header provides MII-compatible Ethernet PHY helper declarations and inline converters between MII registers, legacy ethtool advertisement masks, modern linkmode bitmaps, flow-control settings, and BMCR fixed-speed encoding.

## Important APIs/Data Structures
`struct mii_if_info` stores PHY address/masks, duplex/autoneg state, GMII support, `net_device`, and MDIO read/write callbacks. External APIs include link checks, autoneg restart, ethtool get/set helpers, GMII probing, media checks, and generic MII ioctl support. Inline helpers include `if_mii()`, `mii_nway_result()`, `mii_duplex()`, many advertisement translators, flow-control helpers, and `mii_bmcr_encode_fixed()`.

## Control Flow
Drivers fill `mii_if_info`, then use helpers to read PHY registers through callbacks, resolve negotiated capabilities, update ethtool-visible state, handle ioctls, and encode requested media settings back into MII registers.

## Dependencies
It includes `linux/if.h`, `linux/linkmode.h`, and `uapi/linux/mii.h`, and references ethtool, netdevice, ioctl, speed, duplex, advertisement, pause, and BMCR constants.

## Integration Points
The file connects older MII-style MAC drivers to the PHY register model, ethtool APIs, linkmode bitmaps, and user-space MII ioctls.

## Risks
Several helpers are explicitly policy decisions, such as negotiation priority and 1000Base-X mapping. Incorrect use can confuse Base-T and Base-X advertisement bits. `min`/state is not protected; drivers must serialize MDIO and link updates.

## Test/Build Signals
Build coverage comes from network drivers using generic MII helpers. Runtime signals include correct ethtool advertised/supported modes, successful autoneg restart, accurate duplex reporting, flow-control resolution, and working MII ioctls.
