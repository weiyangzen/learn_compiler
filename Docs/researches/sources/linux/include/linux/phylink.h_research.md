# Research: sources/linux/include/linux/phylink.h

## Purpose
`phylink.h` defines the PHYLINK interface that coordinates Ethernet MACs, PHYs, fixed links, in-band negotiation, and PCS blocks. It provides the state structures, MAC and PCS callback contracts, and public lifecycle/ethtool APIs for link management.

## Important APIs/Data Structures
- Pause, autonegotiation, PCS negotiation, and MAC capability bit definitions model link policy and supported speeds.
- `struct phylink_link_state` carries advertising, link-partner advertising, interface, speed, duplex, pause, rate matching, link, and autoneg-complete state.
- `struct phylink_config` describes the MAC-side device, operation type, fixed-link polling, MAC-managed power, RX-clock constraints, supported interfaces, EEE/LPI capabilities, and WoL support.
- `struct phylink_mac_ops` defines MAC callbacks for capability discovery, PCS selection, major reconfiguration prepare/config/finish, link up/down, EEE LPI, and Wake-on-LAN.
- `struct phylink_pcs` and `struct phylink_pcs_ops` define PCS supported interfaces and callbacks for validation, in-band capability, enable/disable, pre/post config, state reads, configuration, autoneg restart, link-up programming, EEE, and pre-init.
- Public APIs include `phylink_create()`, `phylink_destroy()`, PHY/fwnode/fixed-link connect helpers, `phylink_mac_change()`, `phylink_pcs_change()`, start/stop, RX clock stop block/unblock, suspend/resume, and ethtool operations.

## Control Flow
A MAC driver creates a phylink instance with its config and ops, connects a PHY/fwnode/fixed link, then starts phylink. Phylink validates capabilities, selects PCS if needed, invokes `mac_prepare()`, `mac_config()`, `pcs_config()`, optional autoneg restart, and `mac_finish()` for major configuration changes. Link state changes from PHY polling/IRQs or PCS in-band status drive `mac_link_down()` and `mac_link_up()` with resolved speed, duplex, and pause parameters.

## Dependencies
The header depends on `linux/phy.h`, spinlocks, workqueues, and EEE definitions. It integrates with device tree/fwnode, ethtool, netdevice, PHY devices, generic PCS implementations, and MAC driver code.

## Integration Points
PHYLINK is the central integration point for modern Ethernet MAC drivers that need to support external PHYs, fixed links, SFP modules, in-band negotiation, SerDes/PCS blocks, EEE, WoL, and ethtool link settings through one state machine.

## Risks
MAC and PCS callbacks have strict semantics: `mac_config()` must not trust invalid state fields, must avoid unnecessary link bouncing, and must separate interface selection from speed/duplex link-up programming. In-band negotiation modes differ by interface, so applying 1000BASE-X, SGMII, or Base-R assumptions incorrectly can break links. WoL, EEE, and RX clock stop handling are power-sensitive and require coordination with PHY flags.

## Test/Build Signals
Build signals include MAC drivers using phylink and PCS providers. Runtime signals include fixed-link operation, external PHY attach/detach, SFP module changes, in-band negotiation, ethtool link setting changes, suspend/resume with WoL, EEE LPI behavior, and link transitions without unnecessary carrier drops.
