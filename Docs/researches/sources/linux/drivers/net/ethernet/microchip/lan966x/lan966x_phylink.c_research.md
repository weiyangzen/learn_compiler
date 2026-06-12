# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_phylink.c

## Purpose
This file implements PHYLINK MAC and PCS callbacks for LAN966x ports, connecting PHY/SerDes link state to LAN966x port configuration.

## Important APIs/Data Structures
It exports `lan966x_phylink_mac_ops` and `lan966x_phylink_pcs_ops`. The callbacks operate on `struct lan966x_port`, `struct lan966x_port_config`, `struct phylink_config`, and `struct phylink_pcs`.

## Control Flow
PHYLINK selects the port PCS object, prepares the MAC by setting SerDes mode when present, configures PCS state through `lan966x_port_pcs_set`, reads PCS state via `lan966x_port_status_get`, brings links up by recording speed/duplex/pause and calling `lan966x_port_config_up`, and brings links down by calling `lan966x_port_config_down` and clearing PCS resets.

## Dependencies
It depends on PHYLINK, PHY/SerDes APIs, netdevice conversion helpers, and LAN966x port configuration helpers declared in `lan966x_main.h`.

## Integration Points
`lan966x_probe_port` creates a PHYLINK instance with these operations and stores a per-port PCS object. Netdev open/stop starts and stops PHYLINK, causing these callbacks to run as link state changes.

## Risks
`mac_config` is intentionally empty, so all meaningful programming occurs in PCS config and link up/down. RGMII speed changes call `phy_set_speed(port->serdes, speed)` without checking `port->serdes` in that specific branch, relying on RGMII ports having a SerDes object. PCS restart is a no-op.

## Test/Build Signals
Runtime validation includes PHYLINK attach/start, link up/down transitions for supported interfaces, SerDes mode programming, correct speed/duplex/pause programming, and stable PCS state polling.
