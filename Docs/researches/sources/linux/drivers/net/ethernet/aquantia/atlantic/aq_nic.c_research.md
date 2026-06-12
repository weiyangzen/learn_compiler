# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_nic.c

## Purpose
`aq_nic.c` is the central Atlantic NIC lifecycle and datapath coordinator. It translates PCI-selected hardware capabilities into `aq_nic_cfg_s`, registers and initializes the Linux `net_device`, allocates vectors and rings, starts/stops hardware datapaths, maps SKBs and XDP frames into TX descriptors, tracks link state, applies ethtool link settings, and coordinates optional PTP, MACsec, flow control, filters, and traffic-class configuration.

## Important APIs/Data Structures
- Module parameters `aq_itr`, `aq_itr_tx`, and `aq_itr_rx` feed interrupt moderation configuration.
- `aq_nic_cfg_start()` initializes defaults, clamps descriptor/vector/RSS/feature settings to hardware capabilities, chooses traffic-class mode, and sets link IRQ placement.
- `aq_nic_ndev_register()`, `aq_nic_ndev_init()`, `aq_nic_init()`, `aq_nic_start()`, `aq_nic_stop()`, `aq_nic_deinit()`, and `aq_nic_shutdown()` form the device lifecycle.
- `aq_nic_map_skb()`, `aq_nic_xmit()`, `aq_nic_xmit_xdpf()`, and the private `aq_nic_map_xdp()` build software ring buffers for hardware TX descriptors.
- `aq_nic_get_stats()`, `aq_nic_get_regs()`, `aq_nic_get_link_ksettings()`, and `aq_nic_set_link_ksettings()` back ethtool-style observability and configuration.
- `aq_nic_setup_tc_mqprio()`, `aq_nic_setup_tc_max_rate()`, and `aq_nic_setup_tc_min_rate()` maintain QoS traffic-class state.

## Control Flow
Initialization starts with `aq_nic_cfg_start()`, then `aq_nic_ndev_register()` prepares firmware/hardware, retrieves or randomizes the MAC address, allocates `aq_vec_s` instances, disables carrier/TX, and calls `register_netdev()`. Runtime open calls `aq_nic_init()`, which resets hardware, initializes PHY state when applicable, allocates/initializes vector rings, and optionally allocates PTP rings. `aq_nic_start()` programs multicast and packet filters, starts all vectors and PTP rings, starts hardware, configures interrupt moderation, installs timers/work items, requests IRQs, exposes real queue counts, maps traffic classes to queues, and wakes TX queues.

TX flow selects the ring from queue mapping and traffic class, checks descriptor availability and loopback blockers, maps the SKB or XDP frame into one or more `aq_ring_buff_s` entries, then calls `hw_ring_tx_xmit()`. Service flow runs from a timer/work item, processes PTP timeout handling, updates link status through firmware, refreshes MACsec work, updates firmware stats under `fwreq_mutex`, and copies hardware counters into `net_device` stats. Stop/deinit reverses timers, IRQs, NAPI/rings, PTP, and firmware deinit.

## Dependencies
This file depends on local NIC abstractions (`aq_nic.h`, `aq_ring.h`, `aq_vec.h`, `aq_hw.h`, `aq_pci_func.h`, `aq_phy.h`, `aq_ptp.h`, `aq_filters.h`, optional `aq_macsec.h`) and Linux networking APIs (`net_device`, `sk_buff`, XDP, ethtool, timers, workqueues, rtnl, VLAN, checksums). Hardware behavior is accessed only through `aq_hw_ops` and `aq_fw_ops`, making this file the bridge between Linux netdev code and A0/B0/ATL2 hardware implementations.

## Integration Points
PCI probe allocates `aq_nic_s` and invokes `aq_nic_cfg_start()`, `aq_nic_ndev_init()`, and `aq_nic_ndev_register()`. Netdev operations outside this subset call into `aq_nic_init/start/stop/deinit`, `aq_nic_xmit`, link settings, MTU/MAC/filter functions, and TC setup. Vector polling calls back into ring clean/fill helpers. PTP hooks are initialized and serviced here and link changes reset PTP offsets. Hardware ops tables in `hw_atl_a0.c` and `hw_atl_b0.c` provide the concrete methods.

## Risks
- Firmware requests are serialized with `fwreq_mutex`; paths that forget it around firmware operations risk races with service work or ethtool operations.
- Descriptor availability and queue stop/wake decisions depend on ring head/tail coherence with hardware updates.
- `aq_nic_map_skb()` assumes IP header access for checksum/GSO classification; unusual non-IP SKBs rely on guarded offload state.
- PTP is disabled when traffic class count exceeds `AQ_HW_PTP_TC`, which can surprise users enabling MQPRIO.
- The listed source contains an apparent duplicated `mod_timer(&self->polling_timer, jiffies +` line in `aq_nic_start()`, which is a build-risk signal in this snapshot.

## Test/Build Signals
Key build coverage would compile the Atlantic driver with MSI-X, MSI/INTx fallback, XDP, PTP, MACsec enabled/disabled, and TC offload configurations. Runtime signals include successful netdev registration/removal, link up/down logs, queue count setup, TX under GSO/VLAN/XDP, PTP ring startup, ethtool stats/register reads, suspend/resume through PCI callbacks, and no warnings from descriptor mapping cleanup paths.
