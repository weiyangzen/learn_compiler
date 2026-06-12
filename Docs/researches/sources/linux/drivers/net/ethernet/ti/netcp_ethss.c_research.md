# Research: sources/linux/drivers/net/ethernet/ti/netcp_ethss.c

## Purpose
This file implements the TI Keystone NetCP Ethernet Subsystem module for 1G GBE, newer GBENU/2U variants, and 10G XGBE. It plugs into the NetCP core as `netcp-gbe` and `netcp-xgbe`, maps subsystem resources from device tree, configures switch/ALE/EMAC/SGMII/XGMII blocks, manages per-interface slave ports, exposes ethtool statistics and timestamp capabilities, and connects NetCP TX/RX hooks to Ethernet-specific behavior.

## Important APIs/Data Structures
- `struct gbe_priv` is the subsystem instance state: mapped register bases, version, port counts, ALE/CPTS objects, TX pipe, statistics arrays, timer, interface lists, secondary slave list, and NetCP device metadata.
- `struct gbe_slave` describes a logical slave port: port/EMAC registers and offsets, port numbers, PHY/link state, link-interface mode, MAC control bits, device-tree nodes, timestamp control, and list linkage.
- `struct gbe_intf` binds a Linux `net_device`/NetCP interface to one `gbe_slave`, a TX pipe, and active VLAN bitmap.
- Register-layout structs and offset structs abstract GBE 1.4, GBENU/2U, and XGBE register differences while using `GBE_REG_ADDR()` for access.
- `struct netcp_ethtool_stat` plus the `gbe13_et_stats`, `gbenu_et_stats`, and `xgbe10_et_stats` tables define ethtool-visible hardware counters.
- `gbe_module` and `xgbe_module` are `struct netcp_module` registrations with probe/open/close/remove/attach/release/address/VLAN/ioctl/hwtstamp callbacks.

## Control Flow
- Module init registers both NetCP modules. Module exit unregisters both.
- `gbe_probe()` validates the device-tree node, chooses max slave count from compatible strings, reads `enable-ale`, `tx-queue`, and `tx-channel`, maps resources through version-specific setup (`set_gbe_ethss14_priv()`, `set_gbenu_ethss_priv()`, or `set_xgbe_ethss10_priv()`), initializes the shared TX pipe, counts configured interfaces, initializes optional secondary ports, creates the CPSW ALE, creates CPTS, initializes the host port, resets hardware stats baselines, starts the periodic timer, and returns `gbe_priv` as instance private data.
- XGBE probe additionally maps SerDes resources and calls `netcp_xgbe_serdes_init()`.
- `gbe_attach()` allocates a `gbe_intf` and per-interface `gbe_slave`, initializes the slave from the interface node, copies the shared TX pipe, installs ethtool ops, and links the interface into `gbe_intf_head`.
- `gbe_open()` configures switch-to-port behavior, stops/resets the slave, programs switch control/statistics, opens the slave port, registers NetCP TX/RX hooks, marks the slave open, updates link state, and registers CPTS.
- `gbe_slave_open()` configures SGMII when needed, resets/configures the EMAC, writes the source MAC, enables ALE forwarding and broadcast entries, attaches a PHY for MAC-PHY SGMII/RGMII/XGMII modes, and starts the PHY.
- The periodic `netcp_ethss_timer()` polls open interface and secondary-port link state, updates accumulated hardware statistics under `hw_stats_lock`, and reschedules itself.
- `gbe_close()` unregisters CPTS and hooks, stops the slave and PHY, disables forwarding, clears open/link state, and leaves instance resources for final `gbe_remove()`.

## Dependencies
- NetCP core contracts from `netcp.h`: `struct netcp_module`, `struct netcp_tx_pipe`, `netcp_txpipe_*`, hook registration, packet metadata, and module interface storage.
- CPSW/ALE helpers from `cpsw.h` and `cpsw_ale.h` for address learning, VLANs, multicast/unicast entries, and port-state control.
- CPTS support from `cpts.h` and conditional `CONFIG_TI_CPTS` timestamp paths.
- Device-tree APIs for resource mapping, child nodes, `slave-port`, `link-interface`, `phy-handle`, `phy-mode`, and compatible strings.
- PHY and networking APIs: `of_phy_connect()`, `phy_start/stop/disconnect`, ethtool link settings, MII ioctl forwarding, VLAN constants, PTP classification/timestamp flags, and netdev carrier state.
- Local helpers in `netcp_sgmii.c` and `netcp_xgbepcsr.c` provide SGMII and XGBE SerDes programming.

## Integration Points
- NetCP core calls the module callbacks for lifecycle and per-interface operations; TX/RX data path integration occurs through `gbe_txhook()` and `gbe_rxhook()`.
- `gbe_txhook()` selects the interface TX pipe and, when CPTS is enabled, marks packets needing hardware TX timestamps.
- `gbe_rxhook()` completes RX timestamping through PHY timestamp APIs or CPTS.
- Address and VLAN updates from NetCP/netdev flow into ALE programming via `gbe_add_addr()`, `gbe_del_addr()`, `gbe_add_vid()`, and `gbe_del_vid()`.
- Ettool hooks expose driver identity, message level, hardware statistics, link settings via PHY, and timestamp capability.
- `gbe_set_rx_mode()` is installed for the two-port GBE compatible and controls ALE learning/flood behavior for promiscuous mode.

## Risks
- Register layout is selected by subsystem ID and compatible string; a wrong device-tree compatible or resource index can map valid memory but program the wrong offsets.
- GBE 1.4 hardware exposes only part of the stats modules at once, requiring `GBE_STATS_CD_SEL`; incorrect locking or visibility selection can corrupt accumulated counters.
- Link state combines PHY state with SGMII/RGMII switch status and uses `atomic_xchg()` to suppress duplicate actions. Missing a poll or using the wrong link-interface mode can leave ALE forwarding or carrier state stale.
- Secondary slave PHY setup derives `phy_mode` from the last initialized slave before iterating all secondary slaves, which is fragile when secondary ports use mixed interface types.
- Timestamp ownership is split between PHY timestamping and CPTS; the code intentionally defers to PHY APIs when available, so mixed hardware needs careful validation.
- `gbe_probe()` opens the shared TX pipe before later ALE/CPTS setup; failure paths rely on devm cleanup and explicit secondary-port cleanup but do not visibly close the TX pipe on every early post-open failure.
- XGBE initialization depends on the SerDes helper returning meaningful errors; lane-check timeout from that helper is not fully propagated.

## Test/Build Signals
- Build coverage should include `netcp-gbe`, `netcp-xgbe`, `CONFIG_TI_CPTS=y/n`, and device-tree configurations for GBE 1.4, GBENU/2U, and XGBE.
- Probe logs should show recognized subsystem versions, valid `tx-channel`, created ALE engine, and no resource translation or SerDes PLL errors.
- Runtime validation should cover interface open/close, PHY attach and link changes, SGMII/RGMII/XGMII link polling, ALE forwarding, broadcast/multicast/unicast address updates, VLAN add/delete, promiscuous mode, ethtool statistics, MII ioctls, and hardware timestamp set/get plus TX/RX timestamp delivery.
