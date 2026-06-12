# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic.h

## Purpose
This header defines the main Cisco enic driver private data model, constants, inline helpers, logging wrappers, interrupt mapping helpers, and cross-file function prototypes.

## Important APIs/data structures
Major constants include driver name/description, many Cisco VIC subsystem IDs, resource maxima (`ENIC_WQ_MAX`, `ENIC_RQ_MAX`, `ENIC_BARS_MAX`), interrupt layout constants, TSO split limits, link-speed/coalescing constants, SR-IOV and port-profile flags, and RFS hash-table sizing.

Key structures are `struct enic_msix_entry`, `struct enic_intr_mod_range`, `struct enic_intr_mod_table`, `struct enic_rx_coal`, `struct enic_port_profile`, `struct enic_rfs_fltr_node`, `struct enic_rfs_flw_tbl`, `struct vxlan_offload`, `struct enic_wq_stats`, `struct enic_rq_stats`, `struct enic_wq`, `struct enic_rq`, and the central `struct enic`. `struct enic` stores netdev/PCI/vNIC handles, BARs, timers/work items, MSI-X tables, device-command locking, MAC and multicast state, SR-IOV/port-profile state, WQ/RQ/CQ/intr arrays, NAPI array, RSS key, stats, VXLAN offload state, and optional admin-channel resources.

## Control flow
Inline helpers map vNIC devices back to netdevs, map RQ/WQ indexes to CQ indexes, map queues to MSI-X interrupt indexes, identify error/notify interrupts under INTx/MSI-X modes, and validate DMA mapping results while incrementing a driver statistic. The header itself does not run lifecycle logic but defines how `enic_main.c`, `enic_dev.c`, `enic_clsf.c`, `enic_ethtool.c`, and `enic_pp.c` share state.

## Dependencies
It includes vNIC internal headers (`vnic_enet.h`, `vnic_dev.h`, queue/CQ/intr/stats/NIC/RSS headers), Linux IRQ support, and page-pool helpers. It is the shared dependency for nearly all enic files in this work item.

## Integration points
Cross-file prototypes include address-list reset, SR-IOV checks, dynamic-vNIC checks, ethtool setup, RSS key programming, and extended CQ selection. The logging wrappers connect vNIC contexts to PCI device or netdev logging. Interrupt helpers are used by main IRQ setup, affinity, and NAPI paths.

## Risks
`struct enic` is the driver-wide state contract; field changes affect probe, open/stop, ethtool, SR-IOV, RFS, and TX/RX paths. Queue/CQ/intr index helpers encode assumptions about MSI-X layout and resource ordering. Statistics structures are read by ethtool through offset-based tables, so field order and type width matter. Optional members under `CONFIG_PCI_IOV` must stay aligned with guarded users.

## Test/build signals
Build signals are successful compilation of all enic objects under combinations of PCI IOV and RFS acceleration. Runtime signals include correct queue counts, MSI-X interrupt assignment, ethtool statistics, RSS/RFS behavior, DMA mapping error accounting, and correct dynamic/SR-IOV behavior.
