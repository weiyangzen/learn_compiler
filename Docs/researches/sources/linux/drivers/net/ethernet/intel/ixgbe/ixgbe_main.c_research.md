# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_19f102d7487f_0001: lines 1-9245
- chunk_dd44351b50ea_0002: lines 9246-12433

## Synthesized Findings

### chunk_19f102d7487f_0001 lines 1-9245

# Chunk Research: chunk_19f102d7487f_0001

Source path: `sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c`
Line range: 1-9245

## Scope

This chunk is the first and largest slice of the Intel ixgbe main driver source. It starts at the module header, includes the PCI ID table, most runtime datapath and lifecycle code, and ends at the `#ifdef IXGBE_FCOE` gate immediately before the FCoE queue-selection and public transmit frame path. It does not include the later `net_device_ops` table definition, probe/remove/module registration, traffic-control handlers after the xmit path, XDP setup entry points, PCI error recovery, or module init/exit.

The visible code is executable driver logic rather than declarations only. It covers:

- Device identity and module parameters.
- MMIO and PCI config access with surprise-removal detection.
- Debug dumping, hardware ownership, interrupt-vector setup, IRQ handlers, NAPI polling, and interrupt moderation.
- Tx/Rx descriptor setup, allocation, cleanup, DMA mapping/unmapping, XDP receive actions, AF_XDP hooks, checksums, VLAN, RSC, RSS, Flow Director ATR, DCB, SR-IOV, macvlan offload, PTP touchpoints, IPsec touchpoints, FCoE conditional touchpoints, and firmware async event handling.
- Open/close, suspend/resume/shutdown helpers, reset/down/up sequencing, statistics, watchdog/service-task subtasks, and transmit offload descriptor construction through `ixgbe_atr()`.

## APIs And Entry Points

Visible global data and module contracts:

- `ixgbe_driver_name`, `ixgbe_driver_string`, `ixgbe_default_device_descr`, `ixgbe_copyright`, and `ixgbe_overheat_msg` identify the driver and user-facing messages.
- `ixgbe_info_tbl[]` maps board enum values to per-MAC `ixgbe_info` objects supplied by other ixgbe files.
- `ixgbe_pci_tbl[]` exposes supported Intel PCI device IDs from 82598 through E610 and is exported through `MODULE_DEVICE_TABLE`.
- Module parameters include `max_vfs` under `CONFIG_PCI_IOV`, `allow_unsupported_sfp`, and `debug`.
- `DEFINE_STATIC_KEY_FALSE(ixgbe_xdp_locking_key)` is exported and used to gate locking for shared XDP Tx rings when CPU count exceeds available XDP queues.
- `ixgbe_wq` is the global service workqueue, allocated outside this chunk.

Visible non-static functions form internal cross-file APIs for the ixgbe driver:

- Register and PCI access: `ixgbe_read_reg()`, `ixgbe_read_pci_cfg_word()`, `ixgbe_write_pci_cfg_word()`.
- Interrupt/NAPI helpers: `ixgbe_irq_rearm_queues()`, `ixgbe_write_eitr()`, `ixgbe_poll()`.
- Ring stats and buffer handling: `ixgbe_update_tx_ring_stats()`, `ixgbe_update_rx_ring_stats()`, `ixgbe_alloc_rx_buffers()`, `ixgbe_process_skb_fields()`, `ixgbe_rx_skb()`, `ixgbe_cleanup_headers()`.
- Ring configuration/resources: `ixgbe_configure_tx_ring()`, `ixgbe_configure_rx_ring()`, `ixgbe_setup_tx_resources()`, `ixgbe_setup_rx_resources()`, `ixgbe_free_tx_resources()`, `ixgbe_free_rx_resources()`.
- RSS/VLAN/MAC filter helpers: `ixgbe_rss_indir_tbl_entries()`, `ixgbe_store_key()`, `ixgbe_store_reta()`, `ixgbe_update_pf_promisc_vlvf()`, `ixgbe_add_mac_filter()`, `ixgbe_del_mac_filter()`, `ixgbe_set_rx_mode()`, and conditionally `ixgbe_full_sync_mac_table()`.
- Lifecycle operations: `ixgbe_open()`, `ixgbe_close()`, `ixgbe_reinit_locked()`, `ixgbe_up()`, `ixgbe_down()`, `ixgbe_reset()`, `ixgbe_disable_rx()`, `ixgbe_disable_tx()`, `ixgbe_update_stats()`.

Visible static entry points are intended for later operation tables or kernel callbacks:

- `ixgbe_tx_timeout()` and `ixgbe_change_mtu()` are netdev operation callbacks referenced by the later `ixgbe_netdev_ops`.
- `ixgbe_resume()`, `ixgbe_suspend()`, and `ixgbe_shutdown()` are PM/shutdown callbacks referenced by later PCI driver structures.
- `ixgbe_intr()`, `ixgbe_msix_other()`, and `ixgbe_msix_clean_rings()` are IRQ handlers registered by `ixgbe_request_irq()`.
- `ixgbe_service_timer()`, `ixgbe_service_task()`, and `ixgbe_recovery_service_task()` are delayed/asynchronous maintenance paths.
- `ixgbe_udp_tunnel_sync()` is exposed through `udp_tunnel_nic_info` instances for VXLAN/Geneve port programming.

## Control Flow

Initialization/open sequence visible in this chunk:

1. `ixgbe_sw_init()` fills `adapter->hw` IDs from PCI config, calls the board-specific `get_invariants()`, allocates static flow tables, MAC table, RSS key, and AF_XDP queue bitmap, sets feature flags by MAC type, initializes locks and DCB/IPsec state, applies module-parameter VF checks, default flow-control and ring sizes, EEPROM params, `__IXGBE_DOWN`, and possibly enables the XDP locking static key.
2. `ixgbe_open()` rejects test mode, marks carrier down, allocates all Tx and Rx descriptor resources, configures hardware through `ixgbe_configure()`, requests IRQs, publishes real queue counts to netdev, initializes PTP, completes hardware bring-up, resets UDP tunnel offload state, and performs extra E610 link setup.
3. `ixgbe_configure()` programs packet buffers, DCB, virtualization, Rx mode/VLANs, IPsec restore, Flow Director init/restore, DCA/FCoE when compiled, then Tx/Rx rings and macvlan forwarding.
4. `ixgbe_up_complete()` takes hardware ownership, configures GPIE and MSI-X/MSI/legacy interrupts, powers optics/PHY, clears `__IXGBE_DOWN`, enables NAPI, configures SFP or non-SFP link, clears/enables interrupts, starts service timer, clears VF stats, sets PF reset-done, and notifies VFs.

Runtime receive flow:

1. Queue interrupts schedule `ixgbe_poll()` via NAPI.
2. `ixgbe_poll()` cleans Tx rings first, then splits Rx budget across Rx rings. AF_XDP rings are handed to zero-copy helpers outside this chunk; normal rings use `ixgbe_clean_rx_irq()`.
3. `ixgbe_clean_rx_irq()` refills descriptors in batches, reads writeback length, orders descriptor reads with `dma_rmb()`, gets/syncs the page buffer, optionally runs XDP, builds or extends an skb, handles multi-descriptor frames/RSC, validates headers, populates checksum/RSS/VLAN/PTP/IPsec/protocol fields, optionally performs FCoE DDP, and submits the skb through GRO.
4. XDP actions may drop, redirect, or transmit through `ixgbe_xmit_xdp_ring()` and `ixgbe_xdp_ring_update_tail_locked()`, both defined later/outside this range.

Runtime transmit and completion flow visible in this chunk:

1. The public skb xmit entry point is just after this chunk, but this chunk contains the descriptor work it relies on.
2. `ixgbe_tso()` prepares context descriptors for TCP/UDP GSO, adjusts IPv4/IPv6 and L4 checksum fields, encodes MSS/L4 length/header length, and passes IPsec metadata into `ixgbe_tx_ctxtdesc()`.
3. `ixgbe_tx_csum()` validates checksum offload type, falls back to `skb_checksum_help()` for unsupported offsets, encodes VLAN/MAC/IP/L4 context, and emits a context descriptor.
4. `ixgbe_tx_map()` maps linear and fragmented skb data to DMA descriptors, splits segments larger than `IXGBE_MAX_DATA_PER_TXD`, records `next_to_watch`, updates BQL and timestamps, advances `next_to_use`, maybe stops the subqueue, and rings the doorbell when needed. On DMA error it unwinds mappings and frees the skb.
5. `ixgbe_clean_tx_irq()` walks completed packets by `next_to_watch`, unmaps DMA, frees skb/XDP frames, updates ring and q-vector stats, wakes stopped subqueues, and invokes Tx hang detection/reset when progress stalls.
6. `ixgbe_atr()` samples eligible TCP IPv4/IPv6 flows, handles recognized VXLAN/Geneve encapsulation, constructs Flow Director ATR hash inputs with inverted ports/addresses for Rx steering, and programs a signature filter.

Interrupt and service-task flow:

- `ixgbe_configure_msix()` maps queue vectors and "other" causes through IVAR/EITR/EIAC. MSI/legacy uses `ixgbe_configure_msi_and_legacy()`.
- Queue MSI-X interrupts call `ixgbe_msix_clean_rings()`, while non-queue causes call `ixgbe_msix_other()`. Legacy/MSI calls `ixgbe_intr()`.
- Non-queue IRQs handle link status, mailbox, firmware events, PHY interrupts, ECC reset requests, Flow Director full events, SFP events, overtemperature, fan failure, and PTP PPS before re-enabling interrupts.
- `ixgbe_service_task()` is the central deferred maintenance dispatcher. It handles surprise removal, firmware fatal/recovery states, E610 async firmware events/media checks, reset requests, PHY/SFP/link/overtemp/watchdog/FDIR/hang/PTP subtasks, then clears `__IXGBE_SERVICE_SCHED`.
- `ixgbe_service_timer()` periodically queues the service task, polling faster when link update is pending.

Down/reset/close flow:

- `ixgbe_reinit_locked()` serializes with `__IXGBE_RESETTING`, forces link down for firmware PHY, calls `ixgbe_down()`, waits for SR-IOV VFs, calls `ixgbe_up()`, refreshes E610 firmware version, and clears resetting state.
- `ixgbe_down()` sets `__IXGBE_DOWN`, stops netdev queues/carrier, disables Rx and interrupts, disables NAPI, stops service timer, marks VFs inactive, disables Tx, resets hardware if PCI channel is online, powers down optics, cleans Tx/Rx rings, and disables E610 link-status events.
- `ixgbe_reset()` serializes SFP init, clears SFP/link flags, calls `hw->mac.ops.init_hw()`, flushes software MAC filters, restores default RAR/SAN pool, resets PTP if active, and powers PHY based on netdev/WoL state.
- `ixgbe_close()` stops PTP, calls `ixgbe_close_suspend()` when present, frees Flow Director filters, and releases hardware control.
- Suspend/shutdown paths detach netdev, close if running, clear interrupt scheme outside this chunk, configure wake filters, set D3 wake state, and manage PCI power.

## State And Data Effects

Adapter state bits are the central synchronization contract:

- `__IXGBE_DOWN`, `__IXGBE_REMOVING`, `__IXGBE_SERVICE_SCHED`, `__IXGBE_SERVICE_INITED`, `__IXGBE_RESET_REQUESTED`, `__IXGBE_RESETTING`, `__IXGBE_IN_SFP_INIT`, `__IXGBE_DISABLED`, `__IXGBE_TESTING`, and PTP state bits control scheduling, reset/down exclusion, SFP serialization, and PM behavior.
- Ring state bits include hang-check arming, FDIR init done, XPS init done, Rx FCoE, Rx 3K buffers, build-skb mode, RSC enabled, and UDP zero-checksum erratum handling.
- Feature flags in `adapter->flags` and `flags2` drive SR-IOV, DCB, DCA, FCoE, Flow Director, RSC, temp/fan sensors, SFP detection, VLAN promiscuous mode, EEE, firmware events, firmware rollback/API mismatch, and no-media handling.

Hardware state effects:

- MMIO writes configure interrupt masks/causes, IVAR/EITR/EIAC/GPIE, descriptor base/len/head/tail registers, SRRCTL/RXDCTL/TXDCTL, RXCTRL/DMATXCTL/RDRXCTL/RFCTL/MRQC/MTQC/RETA/RSS key, VLAN VFTA/VLVF/VLVFB, MAC RAR filters, VMDq/SR-IOV registers, Flow Director tables, packet buffer thresholds, VXLAN/Geneve ports, wake registers, and flow-control thresholds.
- PCI config reads are used for parent-bus link information, completion timeout, VF error status, and removal detection. PCI writes are wrapped by removal checks.
- Firmware/PHY operations are abstracted through `hw->mac.ops`, `hw->phy.ops`, EEPROM ops, ACI event helpers, and E610 link-status event configuration.

Software-owned ring state:

- Tx rings maintain descriptor memory, DMA address, `tx_buffer_info`, `next_to_use`, `next_to_clean`, BQL queue state, ATR sampling counters, queue/reg indices, and XSK/XDP metadata.
- Rx rings maintain descriptor memory, `rx_buffer_info`, `next_to_use`, `next_to_clean`, `next_to_alloc`, page recycling bias, XDP rxq info, XSK pool binding, buffer size/offset, RSC counters, and per-ring error/stat counters.
- RX page recycling relies on page refcount biasing, DMA sync for CPU/device ownership, and delayed unmapping for chained first buffers.
- TX mapping relies on `next_to_watch` as completion anchor and memory barriers before publishing descriptors to hardware.

Netdev-visible state:

- Queue counts are published with `netif_set_real_num_tx_queues()` and `netif_set_real_num_rx_queues()`.
- Carrier and queues are driven by watchdog link transitions and down/up flows.
- `netdev->features` controls VLAN strip/filter, RXALL, RXCSUM, RXHASH, and other offload paths.
- `netdev->stats` is updated from ring stats and hardware counters; VF stats are maintained separately with saved reset counters.
- MAC/VLAN multicast/unicast filters are synchronized into hardware and may force promiscuous mode when hardware tables are exhausted.

## Dependencies

Local ixgbe headers provide almost all hardware-specific definitions and helper macros: `ixgbe.h`, `ixgbe_common.h`, `ixgbe_e610.h`, `ixgbe_dcb_82599.h`, `ixgbe_mbx.h`, `ixgbe_phy.h`, `ixgbe_sriov.h`, `ixgbe_model.h`, `ixgbe_txrx_common.h`, and `devlink/devlink.h`.

External Linux subsystems used directly in this chunk include:

- PCI/PM/MSI-X and PCIe config helpers.
- netdev, NAPI, GRO, BQL, VLAN, macvlan, bridge mode, multicast/unicast address sync, queue affinity/XPS, carrier and subqueue APIs.
- DMA mapping/coherent allocation, page allocation/refcounting, vmalloc, NUMA node selection, memory barriers, timers, workqueues, spinlocks/mutexes, bitops, jiffies, and RCU synchronization.
- XDP/BPF redirect, XDP frame conversion, AF_XDP zero-copy hooks, static keys, and XDP rxq memory models.
- UDP tunnel offload, VXLAN/Geneve packet parsing, MPLS protocol checks, IPv4/IPv6/TCP/UDP/SCTP checksum helpers, and skb GSO/checksum APIs.
- DCB/PFC/ETS conditionally, DCA conditionally, FCoE conditionally, PTP hooks, IPsec hooks, SR-IOV/VF mailbox/spoof/MDD helpers, and libie firmware logging for E610.

Important out-of-chunk ixgbe functions called here include queue allocation/interrupt-scheme helpers, VF management, mailbox tasks, Flow Director primitive writers, IPsec restore/Rx/init functions, PTP functions, XSK zero-copy functions, XDP transmit functions, E610 ACI/link helpers, devlink firmware-version refresh, and the eventual public xmit/netdev/probe/remove code later in the same file.

## Risks And Invariants

- Surprise removal handling is pervasive. Any new MMIO/PCI access must respect `ixgbe_removed()`, `ixgbe_check_remove()`, and `ixgbe_check_cfg_remove()` patterns or it may touch a removed device.
- Descriptor ownership depends on barriers: Rx descriptor writeback is ordered by `dma_rmb()`, descriptor publication to hardware uses `wmb()`, and Tx completion publication relies on setting `next_to_watch` only after descriptors are fully written.
- Ring cleanup must mirror mapping paths exactly. Tx DMA unwind distinguishes the first linear mapping from page frags, while Rx cleanup must handle delayed first-frag unmapping, `page_released`, AF_XDP pools, and pagecnt bias.
- Reset/down/open sequencing is tightly coupled to netdev queues, NAPI, IRQ masks, service timer, VF state, PTP, PHY power, and E610 link events. Reordering can cause stale interrupts, dev watchdog false positives, dangling DMA mappings, or VF/PF mailbox failures.
- Tx hang detection is deliberately two-stage and is cleared by pause/PFC XOFF receipt to avoid false positives. Changes to stats, PFC handling, or Tx cleanup can alter reset behavior.
- SR-IOV and VMDq affect queue/register layout, VLAN filtering, RETA programming, RX drop enable, MTQC/MRQC mode, VF enable registers, and malicious-driver detection. Assumptions valid for PF-only mode are not safe when `num_vfs` is nonzero.
- XDP mode constrains MTU and Rx buffer layout. `ixgbe_change_mtu()` enforces `ixgbe_max_xdp_frame_size()`, and Rx ring setup must register the correct XDP memory model before buffer allocation.
- Hardware generation branches are frequent. 82598, 82599, X540, X550, X550EM, x550em_a, and E610 often require different registers, enable polling behavior, temp/SFP events, RSS table sizes, RSC behavior, DCA support, link-event handling, and firmware checks.
- FCoE, DCB, DCA, PCI_IOV, and IPsec compile-time options create large conditional surfaces. A build without those options has different exported/static APIs and state transitions.
- The visible firmware rollback diagnostic appears to print `hw->fw_maj_ver` twice where a minor version may have been intended; this is a local observation only, not proof without checking struct semantics and upstream history.
- `ixgbe_check_illegal_queue()` iterates `IXGBE_MAX_TX_QUEUES` when scanning hardware iCache for E610 MDD fallback; this assumes hardware/register access remains valid for all possible queues, not just currently configured software queues.
- The chunk stops before the public skb xmit functions, so any assessment of Tx preparation must be merged with later queue-selection, skb feature, and `netdev_tx_t` return handling.

## Unresolved Cross-Chunk References

- `static const struct net_device_ops ixgbe_netdev_ops` is only forward-declared in this chunk. Its actual table, including which visible callbacks are exported to the networking stack, appears later.
- `ixgbe_select_queue()`, `ixgbe_xmit_xdp_ring()`, `ixgbe_xmit_frame_ring()`, `__ixgbe_xmit_frame()`, and `ixgbe_xmit_frame()` start after line 9245, so this chunk has Tx descriptor helpers but not the skb entry point that calls them.
- Probe/remove/module registration and PCI error recovery are later in the file; this chunk cannot fully explain allocation of `adapter`, ring arrays, `q_vector`s, MSI-X entries, `ixgbe_wq`, `service_timer`, or the `service_task` work item.
- Interrupt-scheme allocation/teardown helpers such as `ixgbe_init_interrupt_scheme()` and `ixgbe_clear_interrupt_scheme()` are called here but defined outside this range or later in the file.
- Numerous helper calls are defined in sibling ixgbe files, including hardware ops, SR-IOV/VF mailbox operations, DCB programming, Flow Director primitive programming, PTP, IPsec, XSK, FCoE, E610 ACI/link/firmware helpers, and devlink firmware-version refresh.
- The top-level behavior of feature toggles, ethtool, TC flower/u32, bridge/FDB, XDP setup, and netdev features is incomplete because many handlers and operation-table bindings occur after this chunk.
- FCoE-specific continuation is explicitly unresolved: line 9245 opens `#ifdef IXGBE_FCOE`, and the following chunk must cover queue selection and any FCoE transmit behavior before whole-file research can claim complete Tx coverage.


### chunk_dd44351b50ea_0002 lines 9246-12433

# Chunk Research: chunk_dd44351b50ea_0002

Source path: `sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c`
Line range: 9246-12433

## Scope

This chunk is the final large section of `ixgbe_main.c`. It covers transmit entry points, XDP transmit and setup hooks, netdev operations, MAC/MDIO/statistics helpers, DCB and traffic-control setup, cls_u32 Flow Director offload, bridge and macvlan L2 forwarding offload, single-ring quiesce/re-enable helpers, WoL/FW-version helpers, PCI probe/remove, PCI AER recovery, and module registration.

The range begins inside an `IXGBE_FCOE` conditional with `ixgbe_select_queue()` and ends at `module_exit(ixgbe_exit_module)`. It does not include the earlier include/module declarations, many helper definitions used here, or the bodies of most reset/open/close/configuration helpers that this chunk invokes.

## APIs And Entry Points

- `ixgbe_select_queue()` chooses a Tx queue for FCoE/FIP traffic or subordinate macvlan devices. It is wired into `net_device_ops.ndo_select_queue` only under `IXGBE_FCOE`.
- `ixgbe_xmit_xdp_ring()` maps an `xdp_frame` and optional frags into advanced Tx descriptors on an XDP Tx ring and returns `IXGBE_XDP_TX` or `IXGBE_XDP_CONSUMED`.
- `ixgbe_xmit_frame_ring()`, `__ixgbe_xmit_frame()`, and `ixgbe_xmit_frame()` form the normal SKB transmit path used by `ndo_start_xmit`.
- Netdev support APIs in this chunk include `ixgbe_set_mac()`, `ixgbe_ioctl()`, `ixgbe_get_stats64()`, `ixgbe_ndo_get_vf_stats()`, `ixgbe_fix_features()`, `ixgbe_set_features()`, `ixgbe_features_check()`, `ixgbe_ndo_fdb_add()`, bridge get/set link callbacks, XDP BPF callbacks, XDP xmit, and AF_XDP wakeup via the netdev ops table.
- MDIO callbacks `ixgbe_mdio_read()` and `ixgbe_mdio_write()` are assigned to `hw->phy.mdio` during probe and used through MII ioctl infrastructure.
- SAN MAC helpers `ixgbe_add_sanmac_netdev()` and `ixgbe_del_sanmac_netdev()` add/remove the hardware SAN address from `netdev->dev_addrs`.
- DCB and traffic-class APIs include exported `ixgbe_setup_tc()`, `ixgbe_sriov_reinit()` under SR-IOV, `ixgbe_setup_tc_mqprio()`, `__ixgbe_setup_tc()`, and the flow-block callback `ixgbe_setup_tc_block_cb()`.
- cls_u32 offload helpers include hnode add/delete, knode configure/delete, action parsing, jump-table construction, and hardware Flow Director programming through `ixgbe_fdir_*` helpers.
- L2 forwarding offload entry points are `ixgbe_fwd_add()` and `ixgbe_fwd_del()`, wired to `ndo_dfwd_add_station` and `ndo_dfwd_del_station`.
- Ring runtime control APIs `ixgbe_txrx_ring_disable()` and `ixgbe_txrx_ring_enable()` disable or enable one Rx/Tx/XDP queue group while the netdev is running.
- Device lifecycle entry points are `ixgbe_probe()` and `ixgbe_remove()` in the `pci_driver`.
- PCI error-recovery callbacks are `ixgbe_io_error_detected()`, `ixgbe_io_slot_reset()`, and `ixgbe_io_resume()`, collected in `ixgbe_err_handler`.
- Module lifecycle entry points are `ixgbe_init_module()` and `ixgbe_exit_module()`, registered through `module_init()` and `module_exit()`.

## Control Flow

The transmit path starts at `ixgbe_xmit_frame()`, pads small packets to the hardware minimum olinfo payload size, selects either the caller-provided ring or `adapter->tx_ring[skb_get_queue_mapping(skb)]`, rejects disabled rings with `NETDEV_TX_BUSY`, and delegates to `ixgbe_xmit_frame_ring()`. The ring transmit routine precomputes descriptor demand from headlen and frags, may stop the netdev queue if there are not enough descriptors, records the first Tx buffer, handles hardware or software VLAN tags, optionally claims PTP timestamp state, adds SR-IOV context-check flags, applies DCB priority-to-PCP mapping, then selects FCoE, IPsec, TSO, checksum, and ATR processing before calling `ixgbe_tx_map()`. Drop paths free the SKB; timestamp cleanup additionally frees `adapter->ptp_tx_skb`, cancels `ptp_tx_work`, and clears `__IXGBE_PTP_TX_IN_PROGRESS`.

`ixgbe_xmit_xdp_ring()` is a lower-level descriptor builder. It checks descriptor availability for one head descriptor plus XDP frags, stores byte count and frame ownership in the head Tx buffer, DMA-maps the head data and each frag, fills data descriptors, marks only the final descriptor with `IXGBE_TXD_CMD`, orders descriptor visibility with `smp_wmb()`, and advances `ring->next_to_use`. On a mapping failure it walks backward over descriptors already prepared, unmaps DMA mappings, zeroes unmap lengths, and consumes the frame.

Queue selection has two paths. For a subordinate device, `ixgbe_select_queue()` hashes into the subordinate device's traffic-class queue range. For FCoE/FIP with FCoE enabled, it maps either recorded Rx queue or current CPU into the FCoE ring feature indices and offset. Other traffic falls back to `netdev_pick_tx()`.

Statistics collection is lockless. `ixgbe_get_stats64()` enters an RCU read-side section, reads Rx, Tx, and XDP rings with `READ_ONCE()`, and uses `u64_stats_fetch_begin/retry` around per-ring packet and byte counters. Error and multicast counters are copied from `netdev->stats` after the ring totals.

Traffic-class setup is disruptive. `ixgbe_setup_tc()` validates the requested TC count against DCB config and 82598 limitations, closes the running netdev or resets a stopped adapter, clears interrupt resources, updates netdev TC state and DCB flags under `CONFIG_IXGBE_DCB`, validates the hardware priority-to-Rx-buffer mapping, initializes a new interrupt scheme, defragments macvlan pool assignments, and reopens the device if it was running.

cls_u32 offload maps a tc u32 graph onto ixgbe Flow Director state. Hnode callbacks set or clear bits in `adapter->tables`. Knode add/replace checks IPv4 protocol, location bounds, root or jump-table parse model, optional link handles, and action compatibility. Link knodes allocate an `ixgbe_jump_table` plus stored input/mask state and bind a child parse table. Non-link knodes build an `ixgbe_fdir_filter`, parse drop or redirect actions, enforce a single global Flow Director mask across filters, compute the perfect hash, write the perfect filter to hardware, and publish the entry through ethtool FDIR bookkeeping. Delete removes a child-location bit when relevant, tears down child filters and jump-table resources if the deleted knode is a link, or otherwise removes one hardware FDIR entry.

Feature changes normalize software feature flags into adapter reset requirements. `ixgbe_fix_features()` clears LRO when Rx checksum is off, RSC is unsupported, or XDP is active. `ixgbe_set_features()` toggles RSC state, Flow Director perfect/hash capability, RXALL reset requirements, L2 forwarding offload reset, VLAN Rx/filter reprogramming, and calls either `ixgbe_reset_l2fw_offload()`, `ixgbe_do_reset()`, or `ixgbe_set_rx_mode()`.

XDP setup rejects SR-IOV and DCB, rejects rings with RSC or insufficient buffer size, rejects excessive CPU counts relative to XDP queue limits, atomically swaps `adapter->xdp_prog`, and reuses `ixgbe_setup_tc()` when the program-presence state changes. It updates per-ring XDP program pointers for same-mode swaps, drops old BPF refs, wakes AF_XDP queues after enabling XDP, and toggles redirect-target feature state. XDP transmit checks device state and flags, selects a per-CPU XDP ring only when `adapter->xdp_prog` is active, optionally takes `ring->tx_lock` behind the `ixgbe_xdp_locking_key` static branch, transmits frames until one fails, and flushes the tail when requested.

Probe is a long staged initialization pipeline. It rejects unexpected VF devices, enables PCI memory decoding, sets DMA masks, requests BARs, saves PCI state, allocates devlink and netdev storage, maps BAR0, installs hardware operation tables, initializes EEPROM/PHY/MDIO/netdev ops/ethtool ops, calls `ixgbe_sw_init()`, handles E610 firmware recovery mode, reads E610 capabilities and flash data, configures feature bits, resets hardware, enables SR-IOV where configured, validates EEPROM and MAC address, initializes service work/timer and interrupt scheme, initializes ring stats sync state, determines WoL and firmware version, checks PCIe bandwidth, starts hardware, registers devlink port and netdev, initializes optional DCA/SR-IOV/HWMON/debug/MDIO/devlink regions/firmware logging, and has ordered error labels that undo resources from the point of failure.

Remove is the inverse lifecycle path. It unregisters devlink and regions, deinitializes firmware logging and debug state, marks removal, cancels service work, disables E610 link-status events, unregisters MDIO, tears down DCA/HWMON/SAN MAC/SR-IOV/netdev/devlink port/IPsec/interrupts/hardware control, frees DCB IEEE state, iounmaps BARs, releases PCI memory regions, frees Flow Director jump tables and adapter-owned allocations, disables the PCI device if this path owns that transition, frees netdev and devlink, and destroys the E610 ACI mutex.

PCI AER recovery first has an SR-IOV special case. When a VF appears to have caused the PCIe error, it walks up to the root port, reads AER header log dwords, extracts the requestor ID, maps MAC type to VF device ID, finds the offending VF PCI device, issues FLR if present, increments `vferr_refcount`, and returns recovered. Otherwise it detaches the netdev, closes it for suspend when running, disables the PCI device unless permanent failure, and requests slot reset. Slot reset reenables memory, restores saved state, clears `__IXGBE_DISABLED`, wakes from D3, resets hardware, clears WUS, and reports recovered. Resume reopens and reattaches the netdev unless draining a VF error reference count.

Module init creates the global single-threaded workqueue, initializes debug support, registers the PCI driver, and optionally registers DCA notification. Exit unregisters DCA, unregisters the PCI driver, exits debug support, and destroys the workqueue.

## State And Data Effects

- Tx rings: `next_to_use`, descriptor contents, `tx_buffer_info[]`, `next_to_watch`, `tx_stats.tx_busy`, `__IXGBE_TX_DISABLED`, and ring stats are modified in normal SKB, XDP, and ring-disable paths.
- DMA state: XDP transmit creates `DMA_TO_DEVICE` mappings for frame data and frags and records them in Tx buffers for later cleanup; mapping-failure cleanup must match the descriptor walk.
- SKB ownership: successful normal Tx passes ownership to the ring via `first->skb`; drop paths free the SKB and clear the pointer. PTP timestamping takes an extra skb ref in `adapter->ptp_tx_skb`.
- Adapter flags and feature state: DCB, VMDQ, SR-IOV, Flow Director hash/perfect capability, RSC enabled/capable, auto-disable-VF, FCoE capability/enabled, DCA enabled, WoL, and XDP program state are read or written.
- Netdev state: features, hw features, VLAN/MPLS/encapsulation features, xdp features, min/max MTU, priv flags, ops, dcbnl ops, UDP tunnel info, carrier state, name, devlink port binding, subordinate-channel bindings, TC mappings, and bridge mode are configured.
- Hardware registers: this chunk writes Tx/Rx descriptor control registers, interrupt mask/enable registers, bridge/VMDq registers, WUS, PFDTXGSWC, VMD_CTL, DCA control, and many registers indirectly through `hw->mac.ops`, `hw->eeprom.ops`, FDIR helpers, reset/start/link helpers, and ring configuration helpers.
- Flow Director state: `adapter->tables`, `adapter->jump_tables[]`, `child_loc_map`, stored jump input/mask, `adapter->fdir_mask`, `fdir_filter_list`, and hardware perfect filters are maintained under `fdir_perfect_lock` for hardware updates.
- Macvlan/L2 forwarding state: `adapter->fwd_bitmask`, `num_rx_pools`, VMDQ feature limits, subordinate channel IDs, `ixgbe_fwd_adapter` allocations, ring `netdev` pointers, and pool-to-queue mappings are assigned and released.
- XDP state: `adapter->xdp_prog`, per-ring `xdp_prog`, XDP queue count, XSK pool wakeups, redirect-target capability, static-branch-controlled locking, and XDP ring tail writes are managed.
- PCI/device lifecycle state: PCI enable/disable, BAR mapping, driver data, devlink registration, netdev registration, service timer/work, interrupt scheme, DCA requester, SR-IOV VFs, MDIO bus, HWMON sysfs, firmware logging, and E610 ACI lock ownership are established and torn down.
- Error recovery state: `__IXGBE_SERVICE_INITED`, `__IXGBE_DISABLED`, `__IXGBE_REMOVING`, netif device attached/detached state, and `vferr_refcount` determine recovery behavior.

## Dependencies

- Core Linux networking APIs: `struct net_device_ops`, SKB helpers, VLAN helpers, traffic-control setup, flow block callbacks, cls_u32 offload structs, tc actions, macvlan offload APIs, bridge netlink helpers, XDP/BPF netdev APIs, AF_XDP wakeup, NAPI, RCU, RTNL, and u64 stats synchronization.
- PCI and device APIs: PCI probe/remove/error handlers, PCI resource management, DMA mask setup, BAR mapping, AER capability reads, FLR, device wakeup, devlink registration, and PM ops.
- ixgbe helpers defined outside this chunk: reset/open/close/down/up paths, interrupt scheme allocation, ring configuration and cleanup, Rx/Tx resource setup, Flow Director helpers, ATR/TSO/checksum/FCoE/IPsec transmit helpers, MAC/VLAN/filter programming, SR-IOV management, DCB config, PTP hwtstamp, XSK setup/wakeup, devlink/fwlog/debug/HWMON support, E610 flash/caps/ACI support, and hardware register access helpers.
- Hardware operation tables installed from `ixgbe_info_tbl[ent->driver_data]`: MAC, link, EEPROM, PHY, and mailbox operations are copied during probe and used throughout this chunk.
- Compile-time feature gates materially change the API surface: `IXGBE_FCOE`, `CONFIG_PCI_IOV`, `CONFIG_IXGBE_IPSEC`, `CONFIG_IXGBE_DCB`, `CONFIG_NET_CLS_ACT`, `CONFIG_IXGBE_DCA`, `CONFIG_IXGBE_HWMON`, and `CONFIG_DCB`.
- Data structures from ixgbe headers include `struct ixgbe_adapter`, `struct ixgbe_ring`, `struct ixgbe_tx_buffer`, `struct ixgbe_fdir_filter`, `union ixgbe_atr_input`, `struct ixgbe_jump_table`, `struct ixgbe_fwd_adapter`, `struct ixgbe_hw`, ring feature indexes, state bits, flags, and register/descriptor macros.
- External parser model data such as `ixgbe_ipv4_jumps` and match field tables from `ixgbe_model.h` are required for cls_u32 offload to interpret tc keys and link handles.

## Risks And Invariants

- Descriptor accounting is a hard invariant. `ixgbe_xmit_frame_ring()` must reserve enough descriptors for all SKB fragments plus context/gap descriptors, and `ixgbe_xmit_xdp_ring()` must not overrun ring space when XDP frags are present.
- Tx descriptor ordering depends on `smp_wmb()` before publishing `next_to_watch` and on `wmb()` before ringing XDP tail. Weakening these barriers can race cleanup or hardware fetch.
- Timestamp state is single-flight. If the Tx path claims `__IXGBE_PTP_TX_IN_PROGRESS` and later drops or fails mapping, it must cancel work, release `ptp_tx_skb`, and clear the bit or future timestamps can stall.
- `ixgbe_setup_tc()` is disruptive and reentrant-sensitive: it closes/resets the device, clears and rebuilds interrupts, and may reopen. Callers such as XDP setup, SR-IOV reinit, macvlan pool changes, and mqprio must tolerate this reset boundary.
- DCB, XDP, SR-IOV, RSC/LRO, ATR, perfect Flow Director, and L2 forwarding offload have explicit mutual exclusions. Missing one exclusion can create incompatible queue layouts or unsupported hardware modes.
- cls_u32 offload assumes IPv4 and chain 0 only, rejects hash tables with divisors, and requires all installed perfect filters to share one mask. Userspace-visible tc configuration can fail if it violates those hardware constraints.
- cls_u32 location handling uses `loc - 1` for child location maps while root hardware programming uses `loc`; invalid zero or out-of-range handles would be risky if not rejected by tc/core assumptions or earlier checks.
- Flow Director updates must remain protected by `adapter->fdir_perfect_lock` around hardware and software list changes; partial failure after hardware writes or mask changes would desynchronize ethtool and hardware state.
- Macvlan forwarding offload relies on destination-MAC filtering capability and single-queue subordinate devices. It also mutates `IXGBE_FLAG_SRIOV_ENABLED` to enter VMDQ mode even for L2 forwarding, so feature interactions with real SR-IOV need care.
- `ixgbe_fwd_add()` allocates `accel` before optionally calling `ixgbe_fwd_ring_up()`, but on a `ixgbe_fwd_ring_up()` error the visible code returns `ERR_PTR(err)` without freeing `accel` or clearing the pool bit. Cross-check with callers or surrounding kernel version is needed before changing this path.
- Probe error labels depend on precise initialization order. Moving allocations or side effects across labels can leak resources, double-free state, or dereference `adapter` before it exists.
- Devlink lock lifetime spans port registration and netdev registration in probe. Error paths must unlock exactly once and unregister only objects that were registered.
- PCI AER VF detection reads root-port AER logs and infers VF identity from requestor ID bits. This is hardware-family-specific and intentionally bypasses full PF reset for recoverable VF errors.
- `ixgbe_remove()` must cancel service work before tearing down resources it may touch, and must unregister netdev before freeing rings and adapter allocations.
- `ixgbe_validate_rtr()` modifies `IXGBE_RTRUP2TC` based on extracted priority mappings; the local bit clearing expression is subtle and should be compared against the register layout before any maintenance changes.

## Unresolved Cross-Chunk References

- The opening `#ifdef IXGBE_FCOE` for `ixgbe_select_queue()` is before line 9246; this chunk starts at the function body and only shows the closing `#endif`.
- Normal Tx offload helpers `ixgbe_tso()`, `ixgbe_tx_csum()`, `ixgbe_tx_map()`, `ixgbe_atr()`, FCoE FSO helpers, IPsec Tx helpers, and descriptor stop logic are defined before this chunk.
- Ring allocation, cleanup, interrupt scheme management, reset, open, close, suspend, shutdown, watchdog, service task, and stats update implementations are earlier in `ixgbe_main.c`.
- SR-IOV ndo callbacks referenced in `ixgbe_netdev_ops` are outside this chunk, including VF MAC/VLAN/rate/spoof/link/RSS/trust/config handlers and `ixgbe_pci_sriov_configure()`.
- XSK helpers `ixgbe_xsk_pool_setup()` and `ixgbe_xsk_wakeup()` are declared or implemented outside this visible range.
- PTP hwtstamp callbacks and PTP Tx work behavior are outside this chunk, though this transmit path manipulates their state.
- Devlink, firmware logging, debug, HWMON, DCA, E610 flash/caps/recovery helpers, and hardware operation tables are external dependencies not defined here.
- `ixgbe_model.h` parse tables and match-field callbacks determine which cls_u32 keys are accepted; this chunk only consumes those tables.
- Module globals such as `ixgbe_driver_name`, `ixgbe_driver_string`, `ixgbe_pci_tbl`, `ixgbe_info_tbl`, `max_vfs`, `allow_unsupported_sfp`, `debug`, `ixgbe_wq`, and the DCA notifier are declared before this chunk.

