# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede.h

## Purpose

`qede.h` is the central private header for the QEDE Ethernet driver. It defines the driver's device state, queue state, statistics layout, flags, ring constants, reload arguments, fastpath structures, and cross-file function prototypes used by main, fastpath, filter, ethtool, DCB, PTP, XDP, and optional RDMA code.

## Important APIs and Data Structures

- Device state: `struct qede_dev` stores the QED core device, netdev, PCI/devlink pointers, ops tables, flags, queue counts, locks, state, RSS config, VLAN list, tunnel ports, aRFS state, WoL, RDMA info, XDP program, error state, dump config, work items, and statistics lock.
- Statistics: `struct qede_stats_common`, `struct qede_stats_bb`, `struct qede_stats_ah`, and `struct qede_stats` split common counters from chip-family-specific counters.
- Queue structures: `struct qede_rx_queue`, `struct qede_tx_queue`, `struct qede_fastpath`, `struct sw_rx_data`, `struct sw_tx_bd`, `struct sw_tx_xdp`, and `struct qede_agg_info`.
- Configuration structures: `struct qede_vlan`, `struct qede_rdma_dev`, `struct qede_dump_info`, `struct qede_coalesce`, and `struct qede_reload_args`.
- Important macros include `IS_VF()`, `QEDE_MAX_RSS_CNT()`, `QEDE_RSS_COUNT()`, `QEDE_TSS_COUNT()`, queue index conversions, BD DMA helpers, fastpath type bits, special work flags, and ring-size limits.
- Prototypes cover datapath, filtering, aRFS, VLANs, features, RX mode, RSS, XDP, DCB, debug, ethtool, reload, MTU, coalescing, and TC flower offload.

## Control Flow

The header declares, rather than executes, the driver's internal control contracts. Runtime flow centers on `struct qede_dev`: probe/open code initializes it, fastpath code consumes queue and NAPI structures, ethtool and filter code mutate configuration, and slowpath work uses `sp_flags` plus delayed work to process recovery, RX mode, aRFS, AER, and hardware errors.

Queue macros map Linux netdev queue IDs to QEDE fastpath and traffic-class-specific TX queues. RSS and channel counts are derived from `num_queues`, `fp_num_rx`, and `fp_num_tx`, so ethtool channel changes and fastpath allocation must keep those fields consistent.

## Dependencies

- Linux networking and kernel headers: workqueues, netdevice, interrupts, bitmaps, mutexes, BPF/XDP, I/O, and optional CPU rmap.
- QED public headers: `common_hsi.h`, `eth_common.h`, `qed_if.h`, `qed_chain.h`, `qed_eth_if.h`, and `qede_rdma.h`.
- TC flower support headers: `pkt_cls.h` and `tc_act/tc_gact.h`.
- Optional compile-time features: `CONFIG_RFS_ACCEL`, `CONFIG_DCB`, and `CONFIG_QED_RDMA`.

## Integration Points

- Included by the QEDE implementation files in this group: `qede_dcbnl.c`, `qede_ethtool.c`, and `qede_filter.c`.
- Bridges netdev-facing code to QED core operations through `const struct qed_eth_ops *ops`.
- Exposes callbacks used by QED VF bulletin handling, such as `qede_force_mac()` and `qede_udp_ports_update()`.
- Links ethtool operations to filter/aRFS helpers through prototypes such as `qede_add_cls_rule()`, `qede_delete_flow_filter()`, and `qede_get_cls_rule_all()`.
- Optional RDMA state in `qede_rdma_dev` lets the Ethernet driver coordinate recovery and events with QEDR.

## Risks

- Many queue-count macros assume consistent initialization of `num_queues`, `fp_num_rx`, and `fp_num_tx`; stale values can index the wrong fastpath queue.
- `qede_lock` protects driver state but not every field; cross-file callers must follow comments such as "must be called with qede_lock held."
- Feature interactions are dense: XDP, GRO_HW, MTU, RSS, VLAN filtering, aRFS, and DCB all share device state.
- Ring-size constants and queue structures are hardware-facing; changing them without matching QED chain and firmware expectations can break descriptors.
- Conditional prototypes must stay aligned with Makefile object selection and C preprocessor guards.

## Test and Build Signals

- Broad compile coverage should include combinations of `CONFIG_DCB`, `CONFIG_QED_RDMA`, and `CONFIG_RFS_ACCEL`.
- Runtime validation should cover open/close, TX/RX, XDP attach/detach, VLAN add/remove, RSS changes, ethtool stats, coalescing, MTU changes, and recovery work.
- Structure layout issues usually appear as compile failures in QEDE implementation files or runtime queue/ring failures.
- No tests are defined in the header; it is validated by all QEDE object builds and network-driver behavior.
