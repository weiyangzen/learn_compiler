# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_phylink.c

## Purpose
Provides Sparx5 phylink MAC and PCS callbacks. It maps phylink state changes into Sparx5 PCS selection, PCS configuration, link-state reporting, and final MAC speed/duplex/pause programming.

## Important APIs/Data Structures
Exports `sparx5_phylink_pcs_ops` and `sparx5_phylink_mac_ops`. Uses `struct sparx5_port_config`, `struct sparx5_port_status`, `struct phylink_pcs`, and `struct phylink_link_state`. `port_conf_has_changed()` prevents redundant PCS reprogramming.

## Control Flow
`mac_select_pcs` returns `port->phylink_pcs` for SGMII, QSGMII, 1000BASE-X, 2500BASE-X, and Base-R modes. `pcs_config` derives a new port config from phylink negotiation mode and advertising flags, sets in-band/autoneg/pause/media fields, and calls `sparx5_port_pcs_set()` only when the saved config changes. `pcs_get_state` reads hardware status through `sparx5_get_port_status()`. `mac_link_up` programs speed, duplex, and pause using `sparx5_port_config()`.

## Dependencies
Depends on Linux phylink and SFP-facing abstractions, `sparx5_main_regs.h`, `sparx5_main.h`, and `sparx5_port.h`. Base-R media selection depends on `sparx5_is_baser()`.

## Integration Points
The callback tables are installed when ports create phylink instances outside this file. Netdev open/stop starts and stops phylink. Port hardware programming is delegated entirely to `sparx5_port.c`.

## Risks
The `conf.inband` assignment treats both disabled and enabled in-band negotiation modes as in-band, so behavior depends on phylink enum semantics. `mac_link_down` and PCS AN restart are no-ops, making disable/flush sequencing dependent on later config calls and netdev stop.

## Test/Build Signals
Runtime signals include phylink resolving link state, correct speed/duplex after link-up, Base-R versus 1G PCS selection, and errors logged as `port PCS config failed` or `port config failed`. Build signals are callback signature compatibility with the target kernel.
