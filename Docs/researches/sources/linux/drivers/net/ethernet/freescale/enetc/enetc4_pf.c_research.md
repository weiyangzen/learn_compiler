# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc4_pf.c

## Purpose
This file implements the ENETC rev4 PF PCI driver. It probes NXP ENETC4/PPM PF devices, initializes the PF-side `enetc_pf` and `enetc_si` state, configures port/SI resources, creates the netdevice, sets up phylink/MDIO, and wires ENETC4-specific MAC, filtering, loopback, link, and cleanup behavior.

## Important APIs and Data Structures
- `enetc4_pf_probe()` / `enetc4_pf_remove()` are the PCI driver entry and exit points.
- `enetc4_pf_ops` supplies ENETC4-specific primary MAC get/set callbacks used by common PF code.
- `struct enetc_pf` fields used heavily here include `caps`, `num_mfe`, `if_mode`, `pcs`, and `si`.
- `struct enetc_port_caps` is populated from ENETC4 capability registers by `enetc4_get_port_caps()`.
- MAC filtering uses local `struct enetc_mac_addr`, shared `struct enetc_mac_filter`, and NTMP MAFT APIs (`ntmp_maft_add_entry()`, `ntmp_maft_delete_entry()`).
- `enetc4_ndev_ops` exposes netdevice operations; `enetc_pl_mac_ops` exposes phylink MAC operations.

## Control Flow
Probe calls `enetc_pci_probe()`, registers `enetc4_pci_remove()` as a devm cleanup action, validates PF-only register mappings, reads revision/driver data, initializes PF structure/capabilities, initializes MAC addresses and NTMP CBDR, configures port resources, reads SI caps, creates the netdevice, and creates debugfs.

Port setup reads ECAP/PMCAPR/MAF capabilities, allocates RX/TX rings across PF and VSIs, sets VLAN filtering policy, disables MAC promiscuous mode, distributes MSI-X vectors, enables all SIs, configures maximum frame sizes, and installs a random RSS key.

RX mode updates are deferred through `si->rx_mode_task`. The worker takes `rtnl_lock()`, updates per-SI promiscuous bits, clears hash/exact filters when needed, and programs exact unicast filters through MAFT when capacity permits, falling back to hash filters.

Phylink callbacks configure interface mode, set port speed, adjust RGMII/RMII speed/duplex bits, configure pause/half-duplex flow control, and perform graceful RX/TX stop on link down.

## Dependencies
- Common ENETC core helpers: PCI probe/remove, SI caps, SI configuration, MSI-X allocation, TX/RX datapath operations, ethtool ops, timestamp operations.
- Common PF helpers from `enetc_pf_common.c` for MAC setup, netdev setup, MDIO, phylink, VLAN hash filters, and RSS key setup.
- NTMP table-management functions from `ntmp.c` through `enetc4_setup_cbdr()` and MAFT/RSST APIs.
- Hardware register definitions and accessors from `enetc_hw.h`.
- `enetc4_debugfs.h`, phylink, MDIO, PCI, clock, and device-tree APIs.

## Integration Points
- Bound to PCI IDs `NXP_ENETC_PF_DEV_ID` and `NXP_ENETC_PPM_DEV_ID`.
- Reuses shared `enetc_pf_netdev_setup()` but provides ENETC4-specific `net_device_ops`.
- `si->ops` uses ENETC4 RSS callbacks, which route RSS table access through NTMP RSST rather than legacy command descriptors.
- `enetc_mdiobus_create()` and `enetc_phylink_create()` connect the PF to device-tree PHY/PCS configuration.
- Debugfs is created and removed through ENETC4 debugfs helpers.

## Risks
- `enetc4_default_rings_allocation()` divides remaining rings by `pf->caps.num_vsi`; capability values must be sane and nonzero.
- MAC filter updates are asynchronous; incorrect workqueue teardown or missing cancellation could race with netdevice teardown, though remove cancels/destroys the workqueue after unregistering.
- MAFT has limited capacity; fallback hash filtering is lossy by design and may admit hash collisions.
- Link-down graceful stop relies on bounded polling and only warns on timeout, so hardware may remain busy.
- ENETC4 exact-filter programming temporarily enables hash filters to avoid RX loss; failures during MAFT update must clear partial entries correctly.

## Test and Build Signals
- Build coverage comes from compiling the ENETC4 PF driver and its dependencies (`enetc_pf_common`, `enetc_cbdr`, `ntmp`, core ENETC objects).
- Probe tests should cover both supported PCI IDs, missing PF-only BAR mappings, absent/invalid PHY mode, missing reference clock, and MDIO/phylink failures.
- Runtime signals include successful `register_netdev()`, debugfs creation, link up/down behavior, RSS table get/set, VLAN filtering toggles, loopback, and RX mode transitions with unicast overflow.
- Hardware validation should exercise MAFT success and fallback paths, pause behavior, pseudo-MAC paths, QBU-aware stop paths, and cleanup after failed probe stages.
