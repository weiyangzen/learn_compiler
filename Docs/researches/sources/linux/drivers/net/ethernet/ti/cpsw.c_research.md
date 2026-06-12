# Research: sources/linux/drivers/net/ethernet/ti/cpsw.c

## Purpose
`cpsw.c` is the legacy TI CPSW Ethernet platform driver. It binds `ti,cpsw`-style device-tree nodes, creates one netdev for normal switch mode or two netdevs for `dual_emac`, wires CPDMA channels and IRQs, and programs CPSW host/slave ports through the shared ALE, sliver, CPTS, CPDMA, ethtool, XDP, and traffic-control helpers.

## Important APIs/Data Structures
- Module parameters: `debug_level`, `ale_ageout`, `rx_packet_max`, and `descs_pool_size` tune logging, ALE aging, RX packet size, and CPDMA descriptor pool size.
- `for_each_slave(priv, func, ...)` abstracts the normal-vs-dual-EMAC split: normal mode applies operations to all slaves; dual-EMAC applies only `priv->emac_port`.
- Netdev operations are collected in `cpsw_netdev_ops`, including open/stop, transmit, MAC address changes, VLAN filtering, XDP, timestamping, traffic control, and a custom PHY ioctl path.
- Ettool operations are collected in `cpsw_ethtool_ops`, mostly delegating to shared helpers in `cpsw_ethtool.c`.
- Local helpers manage multicast sync (`cpsw_set_mc`, `cpsw_update_vlan_mc`, `cpsw_purge_all_mc`), ALE VLAN entries (`cpsw_add_vlan_ale_entry`), PHY/sliver link programming (`_cpsw_adjust_link`, `cpsw_slave_open`), and host-port initialization.

## Control Flow
- Probe allocates `struct cpsw_common`, maps subsystem/wrapper registers, fetches RX/TX/MISC IRQs, enables runtime PM, parses DT with `cpsw_probe_dt`, allocates slaves, initializes common hardware with `cpsw_init_common`, creates the initial CPDMA RX/TX channels, registers the main netdev, optionally registers a second dual-EMAC netdev, requests IRQs, and enables CPTS interrupt polling.
- `cpsw_ndo_open` resumes the device, sets real queue counts, initializes host and slave ports on first use, creates XDP RX queues, fills RX descriptors, registers CPTS, reapplies VLAN/MQPRIO/CBS state, starts CPDMA, enables interrupts, and increments `usage_count`.
- `cpsw_ndo_stop` purges multicast entries, stops queues, disables NAPI/CPTS/interrupts/CPDMA/ALE when the last netdev closes, stops PHY/sliver state, may resplit queue budgets, decrements `usage_count`, and releases runtime PM.
- RX completion (`cpsw_rx_handler`) maps CPDMA source port to a netdev in dual-EMAC mode, runs XDP if attached, converts page-pool buffers to SKBs for `XDP_PASS`, handles CPSW VLAN encapsulation and CPTS RX timestamps, submits to the stack, and requeues a fresh page.
- TX (`cpsw_ndo_start_xmit`) pads short packets, marks hardware timestamp requests, selects a CPDMA TX channel from queue mapping, submits with the proper port token, and stops/wakes queues based on descriptor availability.
- Suspend/resume take RTNL, close/reopen running netdevs, and switch pinctrl states.

## Dependencies
- Includes and calls the listed CPSW helpers: `cpsw.h`, `cpsw_ale.h`, `cpsw_priv.h`, `cpsw_sl.h`.
- Depends on external Linux networking, PHY, device-tree, runtime-PM, page-pool, XDP/BPF, VLAN, and platform APIs.
- Relies on external local modules not in this work item for CPDMA (`davinci_cpdma.h`) and CPTS (`cpts.h`).

## Integration Points
- `cpsw_slave_index = cpsw_slave_index_priv` lets shared code in `cpsw_priv.c` and `cpsw_ethtool.c` map a netdev to a slave.
- `cpsw_set_channels_common` is called with this file's `cpsw_rx_handler`, preserving front-end-specific RX dispatch while reusing channel resizing logic.
- ALE entries created here are consumed by switch hardware for VLAN filtering, multicast delivery, promiscuous mode, and dual-EMAC isolation.
- PHY connections use either `of_phy_connect`, legacy `phy_connect`, fixed-link registration from DT parsing, or `cpsw_phy_sel`/generic PHY mode setup.

## Risks
- `usage_count` controls shared hardware lifetime for multiple netdevs; mistakes in open/stop error paths can leak enabled NAPI, CPDMA, CPTS, page pools, or runtime PM references.
- Dual-EMAC mode uses reserved VLANs for port isolation; accepting a user VLAN equal to a reserved VLAN is explicitly rejected because it can break separation.
- Promiscuous mode is hardware-wide in dual-EMAC and can unintentionally affect the sibling interface.
- RX page reuse depends on requeueing buffers on downed dual-EMAC ports; incorrect status/source-port handling can shrink the RX descriptor pool.
- Link changes can require resource resplitting when rate-limited TX channels exist.

## Test/Build Signals
- Build coverage needs `CONFIG_TI_CPSW`, CPDMA, PHY, VLAN, BPF/XDP, optional `CONFIG_TI_CPTS`, and optional `CONFIG_NET_POLL_CONTROLLER`.
- Runtime signals include probe log `"initialized device"`, CPSW version logs on open, PHY attach/status logs, VLAN add/remove logs, and TX timeout recovery logs.
- Exercise paths with single-netdev mode, dual-EMAC mode, VLAN add/delete, multicast/promiscuous/allmulti changes, XDP attach/TX/redirect, hardware timestamping, channel resizing, suspend/resume, and fixed-link/PHY-handle DT variants.
