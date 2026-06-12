# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_nic.h

## Purpose
`aq_nic.h` declares the central Atlantic NIC state, configuration, flags, queue mapping helpers, filter bookkeeping, and public NIC-layer APIs used by PCI, netdev, vector, ring, PTP, ethtool, and traffic-control code.

## Important APIs/Data Structures
- `enum aq_fc_mode` and `struct aq_fc_info` model requested/current flow-control state.
- `struct aq_nic_cfg_s` stores hardware caps, netdev features, descriptor counts, vector/IRQ settings, RSS parameters, MTU, VLAN offloads, link mask, PTP/QoS flags, traffic classes, priority map, and per-TC min/max rates.
- NIC flags such as `AQ_NIC_FLAG_STARTED`, `AQ_NIC_FLAG_RESETTING`, `AQ_NIC_PTP_DPATH_UP`, `AQ_NIC_LINK_DOWN`, and hardware error flags are manipulated through `aq_utils` helpers.
- `AQ_NIC_CFG_RING_PER_TC()`, `AQ_NIC_CFG_TCVEC2RING()`, and `AQ_NIC_RING2QMAP()` define the software mapping between traffic classes, vectors, ring IDs, and Linux queue IDs.
- `struct aq_nic_s` is the driver-private `netdev_priv()` object containing vectors, TX ring lookup table, hardware and firmware ops, timers/work, link state, PCI state, MACsec state, PTP state, VLAN/filter tables, and synchronization.
- Function declarations expose lifecycle, TX, stats, link settings, filtering, power, loopback, and TC control operations.

## Control Flow
The header itself has no executable flow beyond `aq_nic_get_dev()`, which returns the parent device used for DMA APIs. It defines the contracts consumed by `aq_pci_func.c` during probe/remove, by netdev and ethtool glue outside this subset, by `aq_vec.c` for vector/ring allocation, by `aq_ring.c` for queue mapping and device lookup, and by `aq_ptp.c` for PTP integration.

## Dependencies
It includes Linux ethtool, XDP, and BPF headers, plus local `aq_common.h`, `aq_rss.h`, and `aq_hw.h`. It forward-declares rings, hardware ops, firmware state, vectors, MACsec, PTP, and filter types to avoid including all implementation headers.

## Integration Points
This is the primary shared contract for the subset. Hardware caps from A0/B0 are installed in `aq_nic_cfg_s`. PCI probe stores `struct pci_dev` and hardware ops in `aq_nic_s`. Vector and ring modules access `aq_nic_s` for queue mapping and netdev references. PTP stores `aq_ptp_s` in `aq_nic_s`, and filter reservation helpers update `aq_hw_rx_fltrs_s`.

## Risks
- Ring/queue mapping macros encode assumptions about 4-TC versus 8-TC modes; mismatched `tc_mode`, `vecs`, or `tcs` can misroute traffic.
- `aq_nic_s` centralizes many subsystems, so lifecycle ordering must ensure members such as `aq_hw`, `aq_fw_ops`, vectors, rings, and PTP state are valid before use.
- Atomic flag constants overlap operational and error state; misuse can block service work or carrier transitions.

## Test/Build Signals
Build success requires the declarations to stay consistent with implementations in `aq_nic.c`, `aq_vec.c`, `aq_ring.c`, `aq_ptp.c`, and PCI glue. Behavioral signals include correct queue count calculations under RSS/TC changes, successful DMA device lookup through `aq_nic_get_dev()`, and no unresolved symbol mismatches when optional MACsec/PTP configs change.
