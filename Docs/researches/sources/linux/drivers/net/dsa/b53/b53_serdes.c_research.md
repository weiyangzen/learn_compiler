# Research: sources/linux/drivers/net/dsa/b53/b53_serdes.c

## Purpose
This file implements optional SerDes/SGMII PCS support for B53 switches, especially Northstar Plus-style devices. It provides phylink PCS callbacks, lane selection, SerDes register block access, link power control, capability advertisement, and lane initialization.

## Important APIs/data structures
The file uses `struct b53_pcs`, embedded in `struct b53_device`, to bind a phylink PCS to a B53 device and SerDes lane. `b53_pcs_ops` supplies `.pcs_get_state`, `.pcs_config`, and `.pcs_an_restart`. Exported functions include `b53_serdes_link_set`, `b53_serdes_phylink_get_caps`, `b53_serdes_phylink_mac_select_pcs`, and `b53_serdes_init`.

## Control flow
SerDes register access writes a block address, optionally switches the active lane, then reads or writes the target offset. Initialization maps the port to a lane through backend-provided `serdes_map_lane`, validates SerDes ID/PHY ID registers, logs lane information, and installs PCS ops in `dev->pcs[lane]`. During phylink setup, capability reporting exposes lane-dependent 1000BASE-X, SGMII, and optionally 2500BASE-X support. PCS config toggles fiber mode for 1000BASE-X, restart asserts `BMCR_ANRESTART`, state reads speed/duplex/link/pause from digital status and BMSR, and link set powers the SerDes up or down via BMCR power-down.

## Dependencies
This file depends on phylink, PHY MII register definitions, DSA, the common B53 register wrappers, `b53_serdes.h`, and backend lane mapping callbacks. In this group, SRAB supplies the SerDes lane map and phylink hook wiring.

## Integration points
`b53_srab.c` calls `b53_serdes_init` when mux configuration reports SGMII and wires SerDes functions into `b53_io_ops` when `CONFIG_B53_SERDES` is enabled. `b53_common.c` delegates phylink PCS selection and link changes through the `b53_io_ops` hooks.

## Risks
Only lanes 0 and 1 are supported (`B53_N_PCS`), so invalid lane mapping returns no PCS. Capability assumptions are inferred from lane number. SerDes register access caches the selected lane in `dev->serdes_lane`; any reset must invalidate that cache. If ID registers read as 0 or all ones, initialization fails and SGMII ports may not expose PCS support.

## Test/build signals
Build coverage requires `CONFIG_B53_SERDES`. Runtime signals include successful SerDes lane log output, phylink seeing expected interfaces, PCS state reflecting link changes, AN restart working, and SRAB SGMII ports selecting a non-NULL PCS.
