# Research: sources/linux/drivers/net/phy/marvell-88x2222.c

## Purpose
`marvell-88x2222.c` supports the Marvell 88X2222 dual-port multi-speed Ethernet transceiver. The host side is XAUI, while the line side can be 10GBASE-R, 1000BASE-X, or SGMII over 1000BASE-X. The driver integrates phylib with the `phy_port` abstraction for SFP/line-side configuration.

## Important APIs and Data Structures
- `struct mv2222_data` stores current line interface, the line-side supported link-mode mask, and SFP link state.
- `mv2222_drivers[]` registers one `phy_driver` for `MARVELL_PHY_ID_88X2222`.
- `mv2222_port_ops` exposes `.link_up`, `.link_down`, and `.configure_mii` to an attached `phy_port`.
- `MV_PCS_CONFIG` selects host XAUI plus line 10GBASE-R, 1000Base-X with AN, or SGMII with AN.
- 1G/SGMII control/status uses vendor-offset registers such as `MV_1GBX_CTRL`, `MV_1GBX_STAT`, `MV_1GBX_ADVERTISE`, and `MV_1GBX_PHY_STAT`.

## Control Flow
- Probe publishes a broad supported link-mode set, allocates private state, and starts with `line_interface = PHY_INTERFACE_MODE_NA`.
- `mv2222_config_init()` rejects any MAC-side interface other than XAUI.
- `mv2222_attach_mii_port()` installs port ops and advertises line-side interfaces 10GBASE-R, 1000BASE-X, and SGMII to the port.
- `mv2222_configure_serdes()` receives the line interface from the port, intersects `phydev->supported` with `port->supported`, programs `MV_PCS_CONFIG`, and attempts to run autonegotiation under the PHY lock if possible.
- `mv2222_config_aneg()` does nothing when no SFP/line interface is present, forces setup for disabled autoneg or 10GBASE-R, and otherwise advertises 1000Base-X pause/full capabilities before enabling 1G autoneg.
- Forced SGMII mode programs BMCR speed bits according to requested speed and supported modes before disabling autoneg.
- Read status first verifies PMA signal detect and SFP link state. It then reads 10G status or 1G/SGMII status depending on current line interface. Timeout counters allow line-mode swapping after repeated unsuccessful autoneg/link checks.
- Suspend disables PMA transmit globally; resume re-enables transmit.

## Dependencies
- Phylib C45 MMD access, link-mode helpers, soft reset polling, and PHY state model.
- `linux/phy_port.h` for line-side port attachment and operations.
- SFP/port integration through `phydev->sfp_bus`, port supported masks, and port link up/down callbacks.
- Marvell PHY ID definitions.

## Integration Points
- MAC-facing integration requires XAUI.
- Line-side integration is externalized through `phy_port`, which selects 10GBASE-R, 1000BASE-X, or SGMII and reports SFP link state.
- Ettool-visible supported modes are initialized broadly at probe and narrowed per port connection in `mv2222_configure_serdes()`.
- Autonegotiation behavior depends on current line type; 10GBASE-R is forced, while 1000Base-X/SGMII can use 1G AN.

## Risks
- `mv2222_read_status_10g()` and `mv2222_read_status_1g()` use function-static timeout counters shared across devices.
- Line-mode fallback can switch from 10G to 1G/SGMII or back based on supported modes; incorrect supported masks can cause undesirable mode cycling.
- `mutex_trylock()` in port configuration means immediate autoneg configuration may be skipped if the PHY lock is busy.
- SFP link state gates link reporting; without a port/SFP link-up callback, PMA signal detect alone is not enough when `sfp_bus` exists.
- Forced speed programming for SGMII validates speed against the current supported mask and returns `-EINVAL` if no compatible mode exists.

## Test and Build Signals
- Build should include `phy_port` support and Marvell ID definitions.
- Runtime validation should cover XAUI rejection/acceptance, port attachment, line interface changes, SFP link up/down callbacks, 10G forced links, 1000Base-X autonegotiation, SGMII forced speeds, line-mode fallback after timeout, suspend/resume TX disable behavior, and soft reset completion polling.
