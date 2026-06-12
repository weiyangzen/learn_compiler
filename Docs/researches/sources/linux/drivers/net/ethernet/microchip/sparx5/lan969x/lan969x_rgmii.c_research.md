# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_rgmii.c

## Purpose
This file configures LAN969x RGMII ports. It selects TX clock frequency and MAC speed, configures MAC tag awareness, applies optional internal RX/TX delay lines from device tree properties, enables GPIO muxing for RGMII pins, and enables the RGMII MAC.

## Important APIs/Data Structures
- `lan969x_port_config_rgmii()` is the exported configuration entry point used by `lan969x_ops`.
- Selector constants encode RGMII clock rates, speed modes, supported clock delays, RGMII port base index, and inter-frame gap values.
- `RGMII_PORT_IDX(port)` maps logical ports 28 and 29 to RGMII hardware indexes 0 and 1.
- Helper functions convert `conf->speed` and device-tree delay values into register selectors.

## Control Flow
Configuration first reads and validates `rx-internal-delay-ps` and `tx-internal-delay-ps`, then programs RX and TX DLL blocks. It next takes the RGMII clock domain out of reset and sets the TX clock selector. GPIOs are muxed to RGMII mode, then MAC enable, inter-frame gap, speed, VLAN awareness, TPID, provider-bridge awareness, and tag length awareness are programmed.

## Dependencies
- LAN969x header and common Sparx5 port configuration structures.
- Device tree properties on `port->of_node`.
- Register macros for `HSIO_WRAP_*` and `DEVRGMII_*`.
- Ethernet constants such as `ETH_P_8021Q` and `ETH_P_8021AD`.

## Integration Points
- `lan969x.c` installs this function in `lan969x_ops.port_config_rgmii`.
- Common phylink/port configuration calls into this path for ports identified by `lan969x_port_is_rgmii()`.
- VLAN port settings from common Sparx5 state drive MAC tag awareness and TPID selection.

## Risks
- Only specific internal delay values are accepted; other device-tree values fail port configuration with `-EINVAL`.
- A delay property of zero maps to the hardware default selector but disables the DLL clock, so semantics differ from a requested 2.5 ns delay.
- GPIO muxing uses `HSIO_WRAP_XMII_CFG(!idx)`, which is compact but depends on exactly two RGMII ports.
- Unsupported speeds fall through to 1000M selectors in helper ternaries, so callers must constrain `conf->speed`.

## Test/Build Signals
- Build requires LAN969x support and RGMII register definitions.
- Runtime tests should bring up ports 28 and 29 at 10M, 100M, and 1000M with all supported delay values.
- Device-tree validation should include missing delays, zero delays, invalid delays, and custom VLAN ethertype modes.
