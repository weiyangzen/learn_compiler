# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_port.c

## Purpose

`lan966x_port.c` owns per-port MAC/PCS bring-up, shutdown, link-status reporting, and ingress/egress QoS programming for LAN966x switch ports. It translates `phylink` port configuration and driver QoS state into register writes across DEV, SYS, QSYS, ANA, REW, AFI, and CHIP_TOP hardware blocks.

## Important APIs/Data Structures

- `lan966x_port_config_down()` and `lan966x_port_config_up()` are the exported link transition wrappers around `lan966x_port_link_down()` and `lan966x_port_link_up()`.
- `lan966x_port_status_get()` reads PCS sticky/link/autoneg status and fills `struct phylink_link_state`.
- `lan966x_port_pcs_set()` applies `struct lan966x_port_config` for interface mode, in-band autonegotiation, preamble behavior, and PCS reset release.
- `lan966x_port_qos_set()` programs the aggregate `struct lan966x_port_qos`, delegating to PCP, DSCP, default priority, PCP rewrite, and DSCP rewrite helpers.
- `lan966x_port_init()` disables learning, forces a down/reset state, optionally initializes FDMA netdev support, and handles QSGMII-style PCS reset release.
- `lan966x_wm_enc()` converts byte watermarks into the compact hardware encoding used by pause and tail-drop registers.

## Control Flow

Port shutdown follows a strict hardware sequence: stop AFI injection, wait for AFI frames to drain, reset PCS Rx, disable MAC Rx, disable switch-port forwarding, stop dequeue, disable pause/PFC, wait for worst-case frame drain, clear half-duplex backpressure, age/flush queues, wait for queue empty status, disable MAC Tx, reset port/MAC clocks, and clear flushing mode.

Port bring-up maps `config->speed` into LAN966x link-speed encodings, updates TAPRIO speed state, sets MAC mode and IFG timing, handles GMII GTX clock enable, configures PFC link-speed metadata, enables PCS, programs pause and flow-control thresholds, writes tail-drop watermarks, enables MAC Rx/Tx, releases clock reset with link speed, enables QSYS port forwarding, and re-enables AFI frame output.

PCS setup chooses in-band autoneg for SGMII, four-lane interface modes, and 1000BASE-X with autoneg. QUSGMII forces full preamble preservation because timestamp metadata relies on it.

QoS setup enables classification from PCP/DEI and DSCP, maps values into hardware priority/drop-precedence tables, applies a default priority, and configures rewrite tables for egress PCP/DEI and DSCP marking.

## Dependencies

- Register access helpers and generated register macros from `lan966x_main.h` and `lan966x_regs.h`.
- Linux networking/PHY APIs from `<linux/netdevice.h>`, `<linux/phy/phy.h>`, and phylink helpers.
- Driver services implemented elsewhere: `lan966x_taprio_speed_set()` and `lan966x_fdma_netdev_init()`.
- Shared constants and structures such as `LAN966X_BUFFER_CELL_SZ`, `LAN966X_SPEED_*`, `NUM_PRIO_QUEUES`, and `struct lan966x_port`.

## Integration Points

- Phylink calls into `lan966x_port_pcs_set()`, `lan966x_port_status_get()`, and the up/down paths through the driver MAC callbacks.
- TAPRIO uses `lan966x_taprio_speed_set()` during link-up to keep TAS guard-band speed state aligned with the current link.
- FDMA transmit/receive setup is conditionally initialized from `lan966x_port_init()` when `lan966x->fdma` is present.
- Switchdev, VLAN, TC, and QoS configuration rely on this file's port enablement and ANA/REW classification state.

## Risks

- The shutdown sequence is ordering-sensitive; enabling dequeue or clearing resets too early can leave stale egress frames or stuck hardware state.
- Timeout loops log errors but continue, so a drain/flush failure may leave later configuration operating on a partially quiesced port.
- `lan966x_port_qos_dscp_set()` writes global DSCP tables while called per port; changes affect classification beyond a single port even though the API is port-scoped.
- In-band autoneg and preamble choices depend on exact interface modes. Incorrect mode mapping can break link negotiation or timestamp delivery.
- Watermark encoding silently clamps large values, so buffer-size changes need validation against hardware range limits.

## Test/Build Signals

- Build signal: this file must compile with the generated register macros and phylink constants for all supported interface modes.
- Link tests should cover 10/100/1000/2500 speeds, SGMII, QSGMII/QUSGMII, 1000BASE-X, 2500BASE-X, pause settings, and link-down/link-up cycling.
- QoS validation should verify PCP/DEI and DSCP classification, default priority, and egress rewrite behavior.
- Runtime diagnostics are register-visible: AFI frame count, QSYS queue availability, PCS link/autoneg status, MAC enable bits, and ANA/REW QoS tables should reflect expected state after transitions.
