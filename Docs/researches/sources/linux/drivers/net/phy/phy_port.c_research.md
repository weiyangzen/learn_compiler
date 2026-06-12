# Research: sources/linux/drivers/net/phy/phy_port.c

## Purpose
`phy_port.c` models physical PHY ports and derives their supported link modes from firmware-described media, pair counts, and MII/SFP interface capabilities. It is used by PHY probing to represent MDI copper/fiber ports, SFP-facing MII ports, and default single-port PHYs.

## Important APIs/Data Structures
- `struct phy_port`: stores supported linkmodes, supported media bitmask, pair count, interface bitmask, list node, parent pointers, MII/SFP flags, and driver ops.
- Allocation APIs: `phy_port_alloc()` and `phy_port_destroy()`.
- Firmware parser: `phy_of_parse_port()` for `ethernet-connector.yaml`-style nodes.
- Capability helpers: `phy_port_update_supported()`, `phy_port_restrict_mediums()`, and `phy_port_get_type()`.
- Shared capability helpers from `phy_caps.c`: `phy_caps_medium_get_supported()`, `phy_caps_from_interface()`, and `phy_caps_linkmodes()`.

## Control Flow
`phy_of_parse_port()` reads the `media` string, converts it to an ethtool medium, validates optional BaseT `pairs`, rejects `pairs` on non-BaseT media, allocates a port, and stores the medium and pair information.

`phy_port_update_supported()` computes linkmodes for the port. If no pair count is set, it derives the maximum default pair count from any already-populated supported modes. It then builds a medium-based supported mask from every medium bit and either copies it into an empty `port->supported` mask or intersects it with manually preloaded modes. For MII ports without media, such as SFP-facing SerDes ports, it derives capabilities from the port's supported `phy_interface_t` bits.

`phy_port_restrict_mediums()` intersects the port's medium set with a caller-provided mask, rejects changes that would leave no media, and filters `port->supported` to match the remaining media. `phy_port_get_type()` maps BaseT to `PORT_TP`, fiber media to `PORT_FIBRE`, and everything else to `PORT_OTHER`.

## Dependencies
- Linux OF/fwnode property APIs and ethtool medium/linkmode metadata.
- `linux/phy_port.h` for `struct phy_port`, helper predicates, and ops.
- Local `phy-caps.h` for translating media and interfaces to linkmodes.

## Integration Points
- `phy_device.c` calls `phy_of_parse_port()` for DT `mdi` children and `phy_port_update_supported()` when attaching ports to a PHY.
- PHY drivers can adjust `port->mediums`, `port->pairs`, `port->interfaces`, or `port->supported` before update/filtering.
- SFP setup in `phy_device.c` creates MII/SFP ports whose support can be derived from interface modes rather than fixed media.
- The aggregate of active port supported masks constrains `phydev->supported`.

## Risks
- Firmware validation is strict: invalid media strings, missing BaseT pairs, unsupported pair counts, or `pairs` on non-BaseT media all abort parsing.
- A port with manually set `supported` modes can be narrowed substantially by medium/pair filtering.
- `phy_port_restrict_mediums()` cannot express a port with no medium, so callers must avoid it for interface-only MII/SFP ports.
- `phy_port_get_type()` is coarse; non-BaseT and non-fiber media collapse to `PORT_OTHER`.

## Test/Build Signals
- Build depends on OF and ethtool medium definitions.
- Runtime signals include parser error returns and `pr_err()` messages for invalid pair configuration.
- Good tests cover BaseT with 1/2/4 pairs, invalid pair counts, non-BaseT with pairs, medium filtering, interface-derived SFP/MII support, and aggregate PHY support narrowing via ports.
