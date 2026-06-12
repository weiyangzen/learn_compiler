# Research: sources/linux/include/linux/phy.h

## Purpose
`phy.h` is the main Ethernet PHY library interface. It defines MDIO bus representation, PHY devices and drivers, PHY state machine states, link-mode and interface-mode helpers, diagnostics data, LED support, and core registration/read/write APIs used by network MAC drivers and PHY drivers.

## Important APIs/Data Structures
- `phy_interface_t` enumerates MAC-to-PHY interface modes such as MII, RMII, RGMII variants, SGMII, USXGMII, Base-X, Base-R, KR, QUSGMII, and high-speed modes.
- `struct mii_bus` models an MDIO bus with C22/C45 read/write callbacks, locking, device map, IRQ map, reset GPIO metadata, and optional shared package state.
- `enum phy_state` defines the phylib state machine from `PHY_DOWN` and `PHY_READY` through `PHY_UP`, `PHY_RUNNING`, `PHY_NOLINK`, `PHY_CABLETEST`, `PHY_HALTED`, and `PHY_ERROR`.
- `struct phy_device` stores a discovered PHY instance: MDIO identity, driver, link status, advertised/supported modes, EEE state, SFP/phylink attachments, interrupt state, cable diagnostics, LEDs, ports, locks, work queue, and driver private data.
- `struct phy_driver` is the driver callback table for reset/probe/config, feature discovery, autonegotiation, status reads, MMD access, interrupts, module EEPROM, cable tests, ethtool stats, EEE, tunables, loopback, SQI/MSE, PLCA, LEDs, update cadence, and MII/MDI port attachment.
- Inline helpers cover interface bitmap operations, `phy_modes()`, `rgmii_clock()`, PHY ID matching, wakeup checks, EEE disabling, and MDIO register access through `phy_read()`, `__phy_read()`, `phy_write()`, and `__phy_write()`.

## Control Flow
The normal flow is: an MDIO bus driver allocates/registers `struct mii_bus`, phylib scans or instantiates `struct phy_device`, a `struct phy_driver` matches by ID or callback, the driver probes and initializes features, the PHY state machine moves through start, link polling or IRQ-driven status updates, and MAC-facing code reacts through `adjust_link` or phylink callbacks. MDIO register helpers route through bus operations and must not be called from interrupt context unless using callbacks explicitly designed for that environment.

## Dependencies
This header depends on kernel networking, ethtool, MDIO/MII, LED, module, timer/workqueue, netlink, refcount, IRQ, polling, atomic, stats, and EEE headers. It also forward-declares or integrates with `net_device`, `phylink`, `sfp_bus`, `phy_port`, `macsec`, PSE, and timestamping structures.

## Integration Points
It is the primary integration layer among Ethernet MAC drivers, MDIO controller drivers, PHY drivers, ethtool, LED class, SFP modules, phylink, timestamping, MACsec, cable-test netlink reporting, PLCA control, and PHY port topology. Many exported functions are implemented by phylib core and consumed across network drivers.

## Risks
The biggest risks are state-machine misuse, calling MDIO accessors in atomic context, modifying link-mode bitmaps after the PHY has started, incorrect C22/C45 register access, missing lock coverage, and callback implementations that sleep in invalid contexts. The extensive optional callback surface means unsupported features must return appropriate errors and leave preinitialized ethtool fields untouched. PHY interface naming and ID matching are ABI-adjacent and must remain stable.

## Test/Build Signals
Build signals include `CONFIG_PHYLIB`, `CONFIG_PHY_PACKAGE`, `CONFIG_LED_TRIGGER_PHY`, `CONFIG_MACSEC`, and many network driver builds. Runtime signals include successful MDIO bus registration, PHY probe/bind, link up/down transitions, ethtool link settings/stats/EEE/PLCA/cable-test operations, LED trigger behavior, suspend/resume, and SFP/phylink integration tests.
