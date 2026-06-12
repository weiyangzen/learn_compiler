# Research: sources/linux/drivers/net/phy/phylink.c

## Purpose
`phylink.c` is the Linux networking glue layer that models the link between a MAC, an optional PCS, an optional external PHY, fixed links, and hot-pluggable SFP modules. It centralizes validation, autonegotiation mode selection, link resolution, MAC/PCS reconfiguration, ethtool operations, EEE/LPI handling, Wake-on-LAN coordination, and SFP attach/detach events.

## Important APIs/Data Structures
- `struct phylink` is the private state object. It tracks the netdev/device owner, MAC ops, PCS, attached PHY, requested/active autonegotiation mode, supported/adverting link masks, current link state, fixed-link GPIO/polling, SFP state, EEE state, WoL state, and resolver work item.
- Exported lifecycle APIs include `phylink_create()`, `phylink_destroy()`, `phylink_start()`, `phylink_stop()`, `phylink_suspend()`, `phylink_resume()`, and `phylink_prepare_resume()`.
- PHY connection APIs include `phylink_connect_phy()`, `phylink_of_phy_connect()`, `phylink_fwnode_phy_connect()`, `phylink_disconnect_phy()`, and `phylink_expects_phy()`.
- Notification APIs include `phylink_mac_change()` and `phylink_pcs_change()`, which schedule the link resolver.
- Ettool APIs include `phylink_ethtool_ksettings_get/set()`, `phylink_ethtool_get/set_pauseparam()`, `phylink_ethtool_get/set_wol()`, `phylink_ethtool_get/set_eee()`, `phylink_ethtool_nway_reset()`, `phylink_get_eee_err()`, `phylink_speed_down()`, and `phylink_speed_up()`.
- Helper exports such as `phylink_set_port_modes()`, `phylink_resolve_c73()`, `phylink_decode_usxgmii_word()`, and C22/C45 PCS helpers support MAC and PCS drivers.

## Control Flow
Creation validates `supported_interfaces`, allocates `struct phylink`, initializes locks/work/timer/default link settings, validates MAC capabilities, parses firmware link mode/fixed-link/SFP state, and registers with the SFP bus if present. Starting performs initial MAC/PCS configuration, clears the stopped-disable bit, starts fixed-link polling or IRQs, starts the PHY, and starts SFP upstream handling.

The core runtime path is `phylink_resolve()`. It locks PHY and phylink state, chooses a link state from fixed-link, PHY, or PCS/MAC in-band status, merges PHY and PCS state when both exist, applies manual pause policy, performs `phylink_major_config()` when interface or forced configuration changes require MAC/PCS reprogramming, then calls `phylink_link_up()` or `phylink_link_down()` when carrier state changes. Major configuration selects a PCS, computes PCS negotiation mode, prepares the MAC, pre/post-configures the PCS, calls `mac_config`, restarts PCS autonegotiation when needed, applies PHY in-band controls, updates SFP signal rate, and restarts PCS polling.

SFP events populate module capabilities, choose an interface, validate support against the MAC/PCS, attach an SFP PHY if present, or configure optical in-band operation without a PHY. Suspend/resume either stop the link or preserve MAC receive operation for MAC-handled WoL, while optionally reducing/restoring PHY speed.

## Dependencies
- Uses public phylib, phylink, ethtool, GPIO, firmware node, OF MDIO, fixed-PHY, workqueue, timer, and rtnetlink infrastructure.
- Depends on local helper headers `phy-caps.h`, `sfp.h`, and `swphy.h`.
- Relies on driver-provided `struct phylink_config`, `struct phylink_mac_ops`, and optional `struct phylink_pcs` operations.
- Delegates PHY media negotiation, EEE, WoL, speed-down/up, and interrupt handling to phylib when a `struct phy_device` is attached.

## Integration Points
- MAC drivers instantiate phylink and provide MAC operations for validation/configuration/link up/link down/EEE/WoL.
- PCS drivers use `phylink_pcs_change()` and the PCS helper operations called by phylink during major configuration.
- PHY drivers connect through direct, OF, or fwnode connection APIs and report state via `phy_link_change`.
- SFP core integrates through `sfp_upstream_ops`, allowing module insertion/removal, module start/stop, link state, and SFP PHY connection to drive phylink reconfiguration.
- Ettool paths use phylink as the policy layer so userspace sees a coherent view across MAC, PCS, PHY, fixed-link, and SFP cases.

## Risks
- Lock ordering across `phydev_mutex`, PHY lock, and `state_mutex` is central; new paths must preserve the existing ordering to avoid deadlocks.
- Interface switching requires forced link-down and major reconfiguration; missing this can leave MAC and PCS programmed for different lanes.
- In-band negotiation behavior depends on both PCS capabilities and advertised masks, so unsupported autoneg combinations must be rejected before programming hardware.
- SFP handling must reconcile module, PHY, MAC, and PCS capabilities; permissive fallback can expose modes not truly supported by hardware.
- WoL and EEE paths intentionally keep some links partially active; careless changes can break suspend/resume or clock-stop requirements.

## Test/Build Signals
- Build coverage should include phylink users with PHY, fixed-link, PCS-only in-band, and SFP configurations.
- Runtime signals include correct carrier transitions, no resolver deadlocks, expected `mac_link_up/down` balance, valid ethtool ksettings/pause/EEE/WoL behavior, and SFP insertion/removal reconfiguration.
- Useful config coverage includes phylib, fixed PHY, SFP, OF/fwnode PHY discovery, EEE-capable PHYs, and MAC-managed PM/WoL users.
