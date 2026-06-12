# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_pf_common.c

## Purpose
This file contains PF functionality shared by legacy ENETC and ENETC4 PF drivers: MAC address setup, PF netdevice feature initialization, external/internal MDIO creation, PCS/phylink creation, default RSS key programming, and VLAN hash filter management.

## Important APIs and Data Structures
- `enetc_pf_set_mac_addr()` validates and applies a PF MAC address.
- `enetc_setup_mac_addresses()` initializes PF and VF primary MAC addresses from device tree, hardware, or random fallback.
- `enetc_pf_netdev_setup()` fills common `net_device` and `enetc_ndev_priv` fields/features.
- `enetc_mdiobus_create()` / `enetc_mdiobus_destroy()` manage external and internal MDIO buses.
- `enetc_phylink_create()` / `enetc_phylink_destroy()` manage phylink.
- `enetc_set_default_rss_key()` programs a random RSS key.
- `enetc_vlan_rx_add_vid()` / `enetc_vlan_rx_del_vid()` maintain active VLANs and hardware hash filters.

## Control Flow
MAC setup tries device-tree MAC for the PF, then hardware-provided primary MAC, then a random MAC, and writes the selected address back through PF ops. VF SIs are initialized similarly without DT addresses.

Netdevice setup assigns core pointers, ethtool ops, feature flags, active offloads, MTU/watchdog values, XDP capabilities for rev1, PSFP offload when supported, and loads the primary MAC into the netdevice.

MDIO creation registers an external OF MDIO bus when a child `mdio` node exists, then creates an internal MDIO bus and PCS when the selected PHY interface needs a PCS. Phylink creation sets MAC capabilities and supported interfaces before calling `phylink_create()`.

VLAN add/delete updates `pf->active_vlans`, recomputes a 64-bit hash table when needed, and writes SI0 VLAN hash registers using revision-specific offsets.

## Dependencies
- Depends on `struct enetc_pf`, `enetc_pf_ops`, MDIO callbacks, phylink, OF net/MDIO helpers, and hardware accessors.
- Uses `enetc_set_ethtool_ops()` and `enetc_set_rss_key()` from ethtool support.
- Calls revision helpers and PSFP enable hooks supplied by ENETC core/PF ops.

## Integration Points
- Called by both `enetc_pf.c` and `enetc4_pf.c`.
- MDIO and phylink objects created here are later used by ethtool link/pause operations and PF phylink callbacks.
- VLAN hash operations are installed as netdevice VLAN add/delete callbacks.

## Risks
- `pf->ops` must be initialized before MAC setup and MDIO/PCS creation.
- Internal MDIO uses manual allocation/free rather than devm; cleanup paths must call `enetc_mdiobus_destroy()`.
- VLAN hash filtering can collide and may accept extra VLANs.
- The XDP and advanced offload gating differs by revision; enabling features on unsupported hardware would misconfigure netdev capabilities.

## Test and Build Signals
- Build should verify both legacy and ENETC4 users link against exported symbols.
- Runtime tests should cover MAC source priority, random fallback, external-only MDIO, internal PCS creation, unsupported PCS ops, phylink creation failure unwind, VLAN add/delete hash updates, and feature flags for rev1 versus ENETC4.
