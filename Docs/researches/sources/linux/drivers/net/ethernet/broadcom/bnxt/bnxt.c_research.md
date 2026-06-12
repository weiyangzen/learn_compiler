# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c33205fc1ffa_0001: lines 1-9570
- chunk_e26195901609_0002: lines 9571-17513

## Synthesized Findings

### chunk_c33205fc1ffa_0001 lines 1-9570

# Chunk Research: chunk_c33205fc1ffa_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt.c`  
Line range: 1-9570

## Scope

This chunk covers the front half of the Broadcom NetXtreme-C/E Linux Ethernet driver implementation. It includes module and PCI identity tables, driver-global constants, TX/RX/NAPI fast paths, TPA/GRO assembly, async firmware completion handling, ring and DMA memory allocation, VNIC/RSS/filter setup, HWRM ring/resource negotiation, interrupt control, coalescing/stat-context setup, and the beginning of context backing-store allocation/configuration.

The chunk stops inside `bnxt_alloc_ctx_mem()`, after RDMA context memory setup has begun, so the remainder of context memory allocation and any later open/close/probe/netdev operations are cross-chunk references.

## APIs And Entry Points Visible In This Chunk

- Module/PCI registration data:
  - `board_info[]` maps internal `enum board_idx` values to device names.
  - `bnxt_pci_tbl[]` maps Broadcom PCI IDs to board indices, with SR-IOV VF IDs conditional on `CONFIG_BNXT_SRIOV`.
  - `MODULE_DEVICE_TABLE(pci, bnxt_pci_tbl)`, module license/description, and `MODULE_IMPORT_NS("NETDEV_INTERNAL")` expose driver identity to the kernel.
- Exported or non-static helpers visible here include:
  - `bnxt_sched_reset_txr()` to schedule TX-ring reset on invalid completions.
  - `bnxt_xmit_get_cfa_action()` to derive a hardware CFA action from skb metadata.
  - `bnxt_alloc_rx_data()` and `bnxt_reuse_rx_data()` for RX buffer provisioning/recycling.
  - `bnxt_fw_health_readl()` for firmware health register reads across config/GRC/BAR spaces.
  - `bnxt_bs_trace_avail()`, `bnxt_set_tpa_flags()`, `bnxt_set_ring_params()`, `bnxt_set_rx_skb_mode()`.
  - Filter and VNIC/HWRM helpers such as `bnxt_insert_usr_fltr()`, `bnxt_del_one_usr_fltr()`, `bnxt_alloc_new_l2_filter()`, `bnxt_hwrm_l2_filter_alloc/free()`, `bnxt_hwrm_cfa_ntuple_filter_alloc/free()`, `bnxt_fill_ipv6_mask()`, `bnxt_hwrm_vnic_set_tpa()`, `bnxt_set_dflt_rss_indir_tbl()`, `bnxt_get_nr_rss_ctxs()`, `bnxt_hwrm_vnic_cfg()`, `bnxt_hwrm_vnic_alloc()`, `bnxt_hwrm_set_ring_coal()`, `bnxt_hwrm_set_coal()`, `bnxt_nq_rings_in_use()`, `__bnxt_hwrm_get_tx_rings()`, `bnxt_copy_ctx_mem()`, and `bnxt_free_ctx_mem()`.
- Netdev/NAPI-facing fast path callbacks in this chunk:
  - `bnxt_start_xmit()` is the transmit callback-style path for skb TX.
  - `bnxt_msix()` schedules NAPI for an MSI-X vector.
  - `bnxt_poll()`, `bnxt_poll_p5()`, and `bnxt_poll_nitroa0()` implement completion polling variants for chip families.
- HWRM/firmware protocol helpers:
  - Driver registration/unregistration: `bnxt_hwrm_func_drv_rgtr()` and `bnxt_hwrm_func_drv_unrgtr()`.
  - Tunnel destination port allocation/free, L2 RX mask programming, VNIC RSS/HDS/TPA/config/allocation/free, ring group/ring/stat-context allocation/free, resource reservation, coalescing capability/configuration, function query, and backing-store capability/configuration.

## Control Flow

### TX path

`bnxt_start_xmit()` maps a queue index from the skb to a `bnxt_tx_ring_info`, handles unsupported queue mappings by dropping, linearizes too-fragmented skbs when needed, and redirects unsupported UDP GSO to `bnxt_sw_udp_gso_xmit()`. It checks descriptor availability and may stop the netdev queue with `netif_txq_try_stop()`.

Descriptor construction supports:

- VLAN insertion through `TX_BD_CFA_META_KEY_VLAN`.
- metadata-derived CFA action through `bnxt_xmit_get_cfa_action()`.
- hardware TX timestamps through either firmware timestamp completions or PTP sequence tracking.
- no-FCS packets.
- TX push for small, readable, non-timestamp packets when the ring is empty and packet size is within `bp->tx_push_thresh`.
- normal DMA mapping of skb head and frags, LSO/checksum descriptor setup, length hints from `bnxt_lhint_arr[]`, queue accounting, batching through `netdev_xmit_more()`, and doorbell kicks through `bnxt_txr_db_kick()`.

Error paths unwind DMA mappings, clear timestamp state, preserve pending doorbell kicks, drop the skb, and increment software drop stats. `__bnxt_tx_int()` consumes TX completions, validates `skb` presence, handles timestamp packets that must wait for a timestamp completion, unmaps DMA, finishes software GSO state, passes PTP packets to PTP code where required, consumes skbs through NAPI, updates `tx_cons`, and wakes queues. Invalid missing-skb completions schedule reset through `bnxt_sched_reset_txr()`.

### RX path

RX buffer provisioning is split between head buffers and aggregate page/netmem buffers:

- `bnxt_alloc_rx_data()` allocates either page-mode buffers or head-pool fragments and writes RX BD DMA addresses.
- `bnxt_alloc_rx_netmem()` allocates aggregate netmem, maintains `rx_agg_bmap`, assigns opaque software indices, and writes aggregate BDs.
- `bnxt_reuse_rx_data()` and `bnxt_reuse_rx_agg_bufs()` recycle descriptors without freeing memory.

`bnxt_rx_pkt()` is the main RX completion dispatcher. It:

- handles TPA aggregate completions, TPA start, and TPA end separately;
- validates paired completion records and aggregate completion availability;
- checks expected RX consumer sequence and schedules RX ring reset on mismatch;
- handles hardware error completions by recycling buffers and possibly scheduling reset;
- optionally builds and runs an XDP buffer path, including multi-frag XDP for aggregate buffers;
- copies small packets, or builds skbs from page/head buffers using `bp->rx_skb_func`;
- appends aggregate fragments into skb or XDP-derived skb;
- sets RSS hash, target netdev/VF-representor, protocol, VLAN tag, checksum state, and RX timestamp;
- delivers packets through `bnxt_deliver_skb()`.

Out-of-memory paths increment `rx_oom_discards`, count against NAPI budget to avoid infinite loops, and recycle/free aggregate state according to whether XDP had taken ownership. `bnxt_force_rx_discard()` is a netpoll/special-ring path that marks completions erroneous so the normal RX machinery recycles buffers.

### TPA/GRO path

TPA start (`bnxt_tpa_start()`) swaps the start packet buffer into `rx_tpa[agg_id]`, records length/hash/VLAN/CFA/header metadata, handles P5+ aggregate ID mapping, and pre-recycles consumed RX descriptors. TPA aggregate completions on P5+ are stored in `tpa_info->agg_arr` by `bnxt_tpa_agg()`. TPA end (`bnxt_tpa_end()`) validates aggregate count, builds/copies the head skb, appends aggregate netmem fragments, sets packet metadata, and optionally calls `bnxt_gro_skb()`.

GRO repair is chip-family-specific:

- `bnxt_gro_func_5730x()` reconstructs headers from payload offset and IPv4/IPv6 assumptions.
- `bnxt_gro_func_5731x()` handles inner/outer offsets and loopback offset quirks.
- `bnxt_gro_func_5750x()` uses newer metadata offsets.

All GRO helpers depend on `CONFIG_INET` for protocol-specific checksum/header updates.

### Completion polling and interrupts

`bnxt_msix()` records an event counter, prefetches the completion entry, and schedules NAPI. `__bnxt_poll_work()` loops over TX/RX/HWRM completions, honoring completion valid bits and DMA read barriers before reading descriptors. It updates TX hardware consumers, calls RX processing, calls HWRM completion handling, flushes XDP redirects, rings pending XDP/TX doorbells, and accumulates event bits for deferred doorbells.

`bnxt_poll_work()` acknowledges/arms completion rings before freeing TX and producing new RX buffers. `__bnxt_poll_work_done()` updates TX completions and RX/aggregate producer doorbells.

`bnxt_poll()` handles older completion-ring style polling. `bnxt_poll_p5()` handles NQ/CQ notification style: it polls the notification queue, dispatches per-CQ work by encoded CQ handle, manages `has_more_work`, completes NAPI, arms NQ, and feeds DIM samples. `bnxt_poll_nitroa0()` is a special Nitro A0 path that forces RX discard for a special ring.

Interrupt helpers `bnxt_disable_int()`, `bnxt_disable_int_sync()`, and `bnxt_enable_int()` doorbell NQ/CQ state and synchronize MSI-X vectors.

### Async firmware events

`bnxt_hwrm_handler()` routes HWRM done, forwarded VF requests, and async events. `bnxt_async_event_process()` decodes firmware async event IDs and sets service-processor event bits for link changes, PF unload, port module events, VF config resets, firmware reset notifications, ring monitor events, echo requests, PHC/PTP updates, deferred HWRM responses, debug-buffer producer wrap tracking, and thermal/error reports. Events that need work call `__bnxt_queue_sp_work()`, and all async events are forwarded to ULPs through `bnxt_ulp_async_events()`.

Firmware reset events update `bp->fw_reset_timestamp`, min/max wait times, firmware health fatal/survival counters, and state bits such as `BNXT_STATE_FW_ACTIVATE_RESET`, `BNXT_STATE_FW_FATAL_COND`, and `BNXT_STATE_FW_NON_FATAL_COND`.

### Memory and ring setup

The chunk includes the allocation/free machinery for:

- TX skbs/descriptors, TX push buffers, inline software GSO buffers, and TX rings.
- RX page pools, head pools, RX descriptor rings, aggregate rings, aggregate bitmaps, TPA metadata, and XDP RX queue registration.
- Completion ring arrays and P5+ sub-CQ rings.
- VNIC attributes, multicast/unicast tables, RSS tables/hash keys, HWRM DMA pool, software/hardware stats, port stats, ring groups, `bnapi` structures, TX/RX ring arrays, and `tx_ring_map`.

`bnxt_set_ring_params()` computes RX/TX/CP ring page counts, masks, aggregate ring sizing, jumbo/TPA/HDS constraints, page-mode RX sizing, and completion-ring capacity. `bnxt_init_ring_struct()` wires allocated software arrays into `bnxt_ring_mem_info` descriptors used by `bnxt_alloc_ring()`. `bnxt_alloc_mem()` is the major allocator for this chunk: on IRQ reinit it allocates `bnapi`, RX/TX rings, stats, filters, and VNICs; every call allocates CP arrays, initializes ring structs, allocates RX/TX/CP rings and VNIC attributes; failure unwinds through `bnxt_free_mem()`.

### Filters, RSS, VNICs, and HWRM resources

L2 filters are stored in RCU hlist hash tables keyed by MAC/VLAN and protected by `ntp_fltr_lock` during insertion/deletion. Reference counts determine when `bnxt_del_l2_filter()` removes an L2 filter. NTUPLE/RFS filters use a bitmap-backed software ID space and may reference L2 filters. User-persistent filters are tracked in `usr_fltr_list`.

RSS setup includes a software indirection table, default table generation, P5+ ring/CP-pair RSS tables, Toeplitz hash support for RFS selection, RSS hash delta/include/exclude programming, and context count calculations based on chip generation and RSS capability flags.

VNIC allocation/configuration maps pre-P5 VNICs to ring groups, maps P5+ VNICs directly to default RX/CP rings, configures MRU/VLAN strip/RDMA mirroring mode, allocates/free RSS COS/LB contexts, programs RSS/HDS/TPA, and tracks firmware VNIC IDs.

HWRM resource setup covers:

- driver registration async-event bitmap and PF VF-request forwarding bitmap;
- tunnel destination port programming for VXLAN, Geneve, and VXLAN-GPE;
- ring group allocation/free for pre-P5 devices;
- ring allocation for NQ/CQ/TX/RX/AGG rings, doorbell setup, async event CR assignment, and ring free;
- resource reservation/query/test for PF and VF, including P5+ distinction between NQ IRQs and completion rings;
- coalescing capability query and ring coalescing programming;
- statistic context allocation/free.

### Context backing store

The chunk begins the backing-store path used by newer firmware/chips:

- `bnxt_hwrm_func_backing_store_qcaps()` and `_v2()` query context memory type capabilities and initialize `bp->ctx->ctx_arr[]`.
- `bnxt_alloc_all_ctx_pg_info()`, `bnxt_alloc_ctx_pg_tbls()`, and `bnxt_setup_ctxm_pg_tbls()` allocate one-level or two-level context page tables.
- `bnxt_hwrm_func_backing_store_cfg()` configures legacy backing-store request fields for QP/SRQ/CQ/VNIC/STAT/MRAV/TIM/TQM.
- `bnxt_hwrm_func_backing_store_cfg_v2()` sends per-type v2 backing-store config requests, including persistent backing-store trace offsets.
- `bnxt_backing_store_cfg_v2()` ensures persistent trace context memory is set up and marks the last configured type.
- `bnxt_copy_ctx_mem()` and helpers copy host context memory for debugging/coredump use.
- `bnxt_free_ctx_mem()` preserves persistent memory unless forced.

The line range ends before `bnxt_alloc_ctx_mem()` finishes, so the final context enable mask/configuration path is unresolved in this chunk.

## State And Data Structures

- Driver-global/static state:
  - `bnxt_pf_wq` is the PF workqueue used for PF service and firmware-reset tasks.
  - `bnxt_vf_req_snif[]` lists HWRM commands a PF asks firmware to forward from VFs.
  - `bnxt_async_events_arr[]` is the baseline async event subscription list.
  - `bnxt_bstore_to_trace[]` maps backing-store context types to firmware debug trace types.
  - `BNXT_FLOW_MASK_NONE`, `BNXT_FLOW_IPV4_MASK_ALL`, and `BNXT_FLOW_IPV6_MASK_ALL` are reusable flow mask constants.
- `struct bnxt` state touched heavily:
  - Feature/capability flags: `bp->flags`, `bp->fw_cap`, `bp->rss_cap`, `bp->phy_flags`, `bp->state`.
  - Ring counts/sizes/masks: `rx_nr_rings`, `tx_nr_rings`, `cp_nr_rings`, page counts, ring masks, aggregate-ring sizes, `max_tpa`, `rx_copybreak`, `rx_buf_use_size`, `rx_buf_size`.
  - Firmware resources: `hw_resc`, `grp_info`, firmware ring IDs, stats context IDs, VNIC IDs, RSS contexts, tunnel destination port IDs.
  - Work/state bits: `sp_event`, firmware health reset state, NAPI event bits, `in_reset`, `tx_fault`.
  - Tables/lists: `bnapi`, `rx_ring`, `tx_ring`, `tx_ring_map`, `vnic_info`, filter hash tables, user filter list, RSS indirection table, context backing-store arrays.
- Ring-local state:
  - TX rings maintain `tx_prod`, `tx_cons`, `tx_hw_cons`, queue index, completion ring pointer, push/inline buffers, DMA-mapped skb descriptors, XDP TX lock, and doorbell metadata.
  - RX rings maintain `rx_prod`, `rx_agg_prod`, `rx_sw_agg_prod`, `rx_next_cons`, page pools, RX/XDP queue info, TPA arrays, aggregate bitmaps, RX and aggregate doorbells, and completion ring pointer.
  - Completion rings maintain raw consumer, event bits, ring arrays for P5+ sub-CQs, DIM state, statistics pointers, and doorbell metadata.
- Memory ownership:
  - TX skb ownership transfers to `tx_buf_ring` until TX completion or error unwind.
  - RX data ownership alternates between page pools, software RX/aggregate rings, TPA slots, XDP buffers, and skbs. The code is explicit about clearing consumed pointers before possible same-index reuse.
  - HWRM request objects are owned by `hwrm_req_init()` and sometimes held across repeated sends via `hwrm_req_hold()/hwrm_req_drop()`.

## Dependencies

Internal headers used directly include `bnxt.h`, `bnxt_hwrm.h`, `bnxt_sriov.h`, `bnxt_ethtool.h`, `bnxt_dcb.h`, `bnxt_xdp.h`, `bnxt_ptp.h`, `bnxt_vfr.h`, `bnxt_tc.h`, `bnxt_devlink.h`, `bnxt_debugfs.h`, `bnxt_coredump.h`, `bnxt_hwmon.h`, and `bnxt_gso.h`.

External kernel subsystems used heavily:

- PCI, DMA coherent/mapping APIs, MSI-X IRQs, workqueues, timers/jiffies.
- netdev queues, NAPI, GRO, skb, VLAN, checksum, RX queue/page-pool, netmem, XDP/BPF, RFS/flow dissector, ethtool RSS contexts.
- HWRM hardware interface definitions from `<linux/bnxt/hsi.h>` and ULP integration from `<linux/bnxt/ulp.h>`.
- PTP/timecounter helpers through BNXT PTP code.
- DIM interrupt moderation (`net_dim`) and CPU/NUMA helpers for page-pool allocation.

Cross-file helper dependencies visible but not defined in this chunk include HWRM request primitives, chip/feature macros, ring index macros, XDP helpers, PTP helpers, VF representor helpers, ULP registration/event helpers, ethtool RSS helpers, RDMA/aux-device accounting helpers, and software UDP GSO helpers.

## Risks And Edge Cases

- Descriptor-ring accounting is sensitive to off-by-one and wrap handling. TX completion validates missing skb pointers and schedules reset; RX completion validates `rx_next_cons` and aggregate completion availability.
- DMA ownership transitions rely on barriers: TX doorbells use `wmb()`, completion readers use valid-bit checks before `dma_rmb()`, and firmware health enables use `smp_wmb()`.
- TX error unwinding must unmap exactly the DMA mappings that succeeded. The normal and push paths have different cleanup rules, and timestamp packets require PTP error cleanup.
- RX OOM handling is complex because buffers may be in normal RX, aggregate netmem, TPA, XDP multi-frag, copied skb, or page-mode skb states. The code often clears pointers before reuse to handle `sw_prod == cons` cases.
- P5/P7 versus older chips have different doorbell formats, completion topology, RSS table layout, aggregate/TPA semantics, ring allocation parameters, and resource reservation accounting.
- Persistent backing-store memory and firmware trace buffers intentionally survive some frees; forced frees must be used carefully.
- Resource reservation may reduce requested RX/TX rings and can invalidate RSS indirection settings, triggering `ethtool_rxfh_indir_lost()`.
- Optional firmware capabilities drive many branches. Missing or older firmware support falls back to inferred masks/defaults for stats, old resource manager behavior, or disabled optional features.
- Filter lifetime uses RCU plus explicit refcounts and `ntp_fltr_lock`; incorrect caller locking could race lookup/free. Several deletion paths are safe only because NAPIs are disabled or netdev is locked.
- `BUG_ON(tpa_info->agg_count >= MAX_SKB_FRAGS)` in `bnxt_tpa_agg()` is a hard failure if firmware/driver accounting goes wrong.
- The line range includes `bnxt_alloc_vnic_attributes()` failure returns without local cleanup of partially allocated VNIC attributes; the caller's unwind through `bnxt_free_mem()` is required for cleanup.

## Unresolved Cross-Chunk References

- The line range ends inside `bnxt_alloc_ctx_mem()`. The remainder of context memory setup, final backing-store configuration call(s), error cleanup, and `BNXT_CTX_FLAG_INITED` state transition must be researched in the next chunk.
- Netdev operations, PCI probe/remove, open/close, reset task/service task implementations, feature changes, MTU changes, and module init/exit are outside this chunk.
- `bnxt_set_tpa()` is forward-declared and used by tunnel port allocation/free but not defined in this range.
- `bnxt_get_max_rings()`, `bnxt_trim_rings()`, `__bnxt_trim_rings()`, `bnxt_get_avail_msix()`, `bnxt_rfs_supported()`, `bnxt_get_rxfh_indir_size()`, `bnxt_rss_ext_op()`, and several ULP/RDMA accounting helpers are referenced but not defined here.
- XDP functions such as `bnxt_xdp_attached()`, `bnxt_xdp_buff_init()`, `bnxt_rx_xdp()`, `bnxt_xdp_build_skb()`, `bnxt_xdp_buff_frags_free()`, and XDP TX completion helpers are declared in other files/headers.
- PTP helpers such as `bnxt_ptp_parse()`, `bnxt_ptp_get_txts_prod()`, `bnxt_tx_ts_cmp()`, `bnxt_get_tx_ts_p5()`, `bnxt_get_rx_ts_p5()`, `bnxt_ptp_pps_event()`, `bnxt_ptp_update_current_time()`, and timecounter helpers are external to this chunk.
- HWRM request lifecycle and command wrappers (`hwrm_req_init`, `__hwrm_req_init`, `hwrm_req_hold`, `hwrm_req_send`, `hwrm_req_send_silent`, `hwrm_req_drop`, `hwrm_update_token`, `bnxt_hwrm_func_cfg_short_req_init`) are core dependencies defined elsewhere.
- Later chunks should confirm how allocated rings/VNICs/stats/context memory are sequenced during device open, reset, close, and error-recovery paths.


### chunk_e26195901609_0002 lines 9571-17513

# Chunk Research: chunk_e26195901609_0002

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt.c`  
Line range: 9571-17513

## Scope Summary

This chunk covers the second half of `bnxt.c`, starting at the tail of firmware backing-store/context-memory setup and continuing through firmware capability discovery, PHY/link programming, resource reservation, VNIC/RSS setup, IRQ/NAPI lifecycle, open/close paths, firmware health/reset recovery, netdev operations, queue-management operations, PCI probe/remove/shutdown, power management, PCI AER recovery, and module registration.

The code is the control-plane core for the Broadcom NetXtreme-C/E Ethernet driver. It coordinates HWRM firmware commands, Linux `net_device` callbacks, PCI resources, MSI-X vectors, per-ring state, auxiliary ULP/RDMA integration, SR-IOV/VF-rep integration, PTP/hwmon/devlink/debug facilities, and periodic workqueue/timer maintenance.

## APIs And Entry Points

- Firmware/resource query and setup:
  - `bnxt_hwrm_func_resc_qcaps()` reads resource min/max values into `bp->hw_resc`, including rings, VNICS, RSS contexts, statistics contexts, and PF VF-reservation strategy.
  - `bnxt_hwrm_func_qcaps()` wraps `__bnxt_hwrm_func_qcaps()`, debug qcaps, queue-port config, context-memory allocation, and resource qcaps for newer resource management.
  - `bnxt_hwrm_ver_get()`, `bnxt_hwrm_fw_set_time()`, `bnxt_hwrm_func_reset()`, `bnxt_fw_init_one_p1/p2/p3()`, and exported `bnxt_fw_init_one()` perform staged firmware initialization.
  - `bnxt_hwrm_error_recovery_qcfg()`, `bnxt_try_map_fw_health_reg()`, `bnxt_map_fw_health_regs()`, and `bnxt_remap_fw_health_regs()` configure firmware-health register access.
  - Crash dump DDR support is allocated/configured by `bnxt_alloc_crash_dump_mem()`, `bnxt_hwrm_crash_dump_mem_cfg()`, and freed by `bnxt_free_crash_dump_mem()`.

- Link/PHY and port controls:
  - `bnxt_hwrm_phy_qcaps()`, `bnxt_hwrm_mac_qcaps()`, `bnxt_update_link()`, `bnxt_report_link()`, `bnxt_hwrm_set_pause()`, `bnxt_hwrm_set_link_setting()`, `bnxt_hwrm_shutdown_link()`, and `bnxt_probe_phy()` query and program physical link state, autonegotiation, FEC, EEE, pause, module status, and link-down reason reporting.
  - `bnxt_hwrm_port_phy_read()` and `bnxt_hwrm_port_phy_write()` back MII/MDIO ioctl operations.
  - `bnxt_hwrm_alloc_wol_fltr()`, `bnxt_hwrm_free_wol_fltr()`, and `bnxt_get_wol_settings()` manage magic-packet WOL filters.
  - `bnxt_hwrm_set_br_mode()`, `bnxt_bridge_getlink()`, and `bnxt_bridge_setlink()` expose bridge VEB/VEPA mode for eligible PFs.

- NIC resource and runtime lifecycle:
  - `bnxt_init_chip()`, `bnxt_init_nic()`, `bnxt_shutdown_nic()`, `bnxt_open_nic()`, `bnxt_half_open_nic()`, `bnxt_half_close_nic()`, `bnxt_close_nic()`, `bnxt_open()`, and `bnxt_close()` form the main bring-up/teardown path.
  - `bnxt_reserve_rings()`, `bnxt_check_rings()`, `_bnxt_get_max_rings()`, `bnxt_get_max_rings()`, `bnxt_set_dflt_rings()`, and `bnxt_init_dflt_ring_mode()` size and reserve RX/TX/CP/stat/VNIC/RSS resources.
  - `bnxt_init_int_mode()`, `bnxt_setup_int_mode()`, `bnxt_change_msix()`, `bnxt_clear_int_mode()`, `bnxt_request_irq()`, and `bnxt_free_irq()` allocate MSI-X vectors, bind interrupts to NAPI contexts, and manage TPH/affinity state.
  - `bnxt_init_napi()`, `bnxt_enable_napi()`, `bnxt_disable_napi()`, and `bnxt_del_napi()` attach and detach NAPI instances.

- VNIC/RSS/filtering:
  - `bnxt_setup_vnic()`, `__bnxt_setup_vnic_p5()`, `bnxt_alloc_and_setup_vnic()`, `bnxt_alloc_rfs_vnics()`, `bnxt_hwrm_vnic_update()`, `bnxt_hwrm_vnic_rss_cfg_p5()`, `bnxt_set_vnic_mru_p5()`, and `bnxt_hwrm_realloc_rss_ctx_vnic()` configure default, RFS, ntuple, and ethtool RSS-context VNICs.
  - `bnxt_cfg_rx_mode()`, `bnxt_set_rx_mode()`, `bnxt_mc_list_updated()`, `bnxt_uc_list_updated()`, and `bnxt_promisc_ok()` maintain unicast/multicast/promiscuous receive masks.
  - `bnxt_rfs_supported()`, `bnxt_rfs_capable()`, `bnxt_rx_flow_steer()`, `bnxt_insert_ntp_filter()`, `bnxt_lookup_ntp_filter_from_idx()`, `bnxt_del_ntp_filter()`, and `bnxt_cfg_ntp_filters()` implement accelerated RFS/ntuple filter tracking and aging when `CONFIG_RFS_ACCEL` is enabled.
  - `bnxt_clear_rss_ctxs()` and `bnxt_del_one_rss_ctx()` clean dynamically created RSS contexts and associated filters.

- Netdev and queue-management callbacks:
  - `bnxt_netdev_ops` binds open, close, transmit, stats, rx mode, ioctl, MAC/MTU changes, feature negotiation, TX timeout, SR-IOV VF controls, TC setup, RFS steering, XDP, bridge, and hwtstamp callbacks.
  - `bnxt_stat_ops` provides queue-level RX/TX/base stats.
  - `bnxt_queue_mgmt_ops` supports queue memory allocation/free/start/stop and RX page-size validation for the newer queue API when `BNXT_SUPPORTS_QUEUE_API(bp)` is true.
  - `bnxt_udp_tunnels` and `bnxt_udp_tunnels_p7` advertise one hardware port entry each for VXLAN/Geneve, plus VXLAN-GPE on P7.

- PCI/module integration:
  - `bnxt_init_board()`, `bnxt_init_one()`, `bnxt_remove_one()`, `bnxt_shutdown()`, `bnxt_suspend()`, `bnxt_resume()`, `bnxt_io_error_detected()`, `bnxt_io_slot_reset()`, and `bnxt_io_resume()` implement probe/remove, shutdown, PM sleep, and PCI AER recovery.
  - `bnxt_pci_driver`, `bnxt_init()`, and `bnxt_exit()` register/unregister the PCI driver and driver debug state.

## Control Flow

- Firmware initialization is staged. Phase 1 resets `bp->fw_cap`, gets HWRM version and firmware version strings, maps preliminary health registers, attempts recovery if version query failed, reads NVM config version, issues function reset, and sets firmware time. Phase 2 queries function capabilities, advanced CFA flow capabilities, error-recovery qcfg, registers the driver with firmware, configures crashdump memory, probes default VF/function/resource state, PTP, DCB, hwmon, ethtool, LED, and PFC watchdog capabilities. Phase 3 derives default RSS/RFS, WOL, cache-line size, and coalescing capability defaults.

- Device open runs through `bnxt_open()` into `bnxt_hwrm_if_change(up=true)` and then `__bnxt_open_nic()`. The inner open path reserves rings, adjusts TX/XDP ring accounting, allocates memory, initializes NAPI and IRQs if requested, initializes rings/VNICs/filters in firmware, enables NAPI/debug/int/TX, starts the periodic timer, probes module status, opens VF reps, initializes PTP timestamp filters, reallocates ethtool RSS-context VNICs, and restores user filters.

- Device close first closes VF reps for PFs, disables TX, clears `BNXT_STATE_OPEN`, waits for service-task/stat readers to drain, clears RSS contexts, frees firmware resources, disables debug/NAPI/timer/SKBs, snapshots stats, releases IRQ/NAPI if requested, and frees memory. The public `bnxt_close()` also forces link shutdown when allowed and notifies firmware with `if_change(up=false)`.

- Ring and IRQ sizing starts from firmware resource limits and current feature flags. Shared-ring mode maps RX/TX onto common CP rings; non-shared mode sums TX CP rings and RX rings. P5+ uses NQs and may reserve separate CP accounting (`cp_p5`). Dynamic MSI-X support can expand/shrink vectors with `pci_msix_alloc_irq_at()`/`pci_msix_free_irq()`.

- Link update is HWRM-driven. `bnxt_update_link()` copies `PORT_PHY_QCFG` output into `bp->link_info`, handles EEE state, FEC, speeds, lanes, module status, and optionally reports carrier transitions. If advertised speeds are no longer supported, the function updates advertisement state and reprograms link settings under `link_lock`.

- Periodic/timer flow is `bnxt_timer()` to `bnxt_queue_sp_work()` events. It checks firmware health, schedules periodic stats, flow stats, RFS filter maintenance, PHY retry, L2 filter retry, and missed-IRQ work. `bnxt_sp_task()` serializes these events and dispatches ULP restart, ntuple configuration, forwarded HWRM requests, stats accumulation, link updates, PHY retries, module checks, TC flow stats, missed IRQ checks, echo replies, hwmon notifications, RX mask update, reset tasks, RX ring reset, and firmware reset/report events.

- Firmware reset recovery is a multi-state delayed-work state machine in `bnxt_fw_reset_task()`. Entry points include health-check exceptions, async firmware reset events, and explicit `bnxt_fw_reset()`. It may wait for registered VFs, close the NIC and unregister firmware, poll firmware down, trigger firmware reset through host register writes, HWRM reset, or OP-TEE reload, re-enable PCI, poll HWRM readiness, reopen the netdev, reapply PTP PPS, update devlink health, restart ULPs/SR-IOV/VF reps, or abort by closing the netdev.

- PCI probe creates the `net_device`, initializes PCI BARs, HWRM resources, firmware phases, doorbell BAR, netdev feature flags, XDP/queue/stat/netdev ops, MAC/DSN/PHY state, L2 filter tables, ring params, auxiliary devices, default rings, interrupt mode, TC offload, devlink, firmware health reporters, and finally registers the netdev. Error labels unwind in reverse-ish order through devlink/TC/IRQ/HWRM/PTP/hwmon/ethtool/PCI/context/crashdump/RSS/free-netdev cleanup.

## State And Data

- `struct bnxt *bp` is the central mutable state object. This chunk reads/writes `bp->flags`, `bp->fw_cap`, `bp->fw_dbg_cap`, `bp->rss_cap`, `bp->state`, `bp->sp_event`, `bp->hw_resc`, `bp->pf`, `bp->vf`, `bp->link_info`, `bp->eee`, `bp->fw_health`, `bp->ptp_cfg`, `bp->vnic_info`, ring arrays, IRQ table, stats buffers, WOL fields, queue IDs, tunnel port IDs, auxdev state, and devlink/TC/hwmon/DCB/PTP integration state.

- Bitfields and feature flags are used heavily:
  - Device/chip/driver capabilities: `BNXT_FLAG_CHIP_P5_PLUS`, `BNXT_FLAG_CHIP_P7`, `BNXT_FLAG_VF`, `BNXT_FLAG_TPA`, `BNXT_FLAG_RFS`, `BNXT_FLAG_SHARED_RINGS`, `BNXT_FLAG_AGG_RINGS`, `BNXT_FLAG_NO_AGG_RINGS`, `BNXT_FLAG_STRIP_VLAN`, `BNXT_FLAG_WOL_CAP`, `BNXT_FLAG_UDP_GSO_CAP`.
  - Firmware capabilities: `BNXT_FW_CAP_*` for PTP, hot reset, error recovery, backing-store V2, link admin, VLAN insertion, advanced flow, resource manager, short commands, PTP PPS/PTM/RTC, live patching, and crashdump/debug support.
  - Runtime state bits: `BNXT_STATE_OPEN`, `BNXT_STATE_HALF_OPEN`, `BNXT_STATE_NAPI_DISABLED`, `BNXT_STATE_IN_SP_TASK`, `BNXT_STATE_READ_STATS`, `BNXT_STATE_IN_FW_RESET`, `BNXT_STATE_ABORT_ERR`, `BNXT_STATE_FW_RESET_DET`, `BNXT_STATE_L2_FILTER_RETRY`, `BNXT_STATE_FW_FATAL_COND`, `BNXT_STATE_FW_NON_FATAL_COND`, `BNXT_STATE_PCI_CHANNEL_IO_FROZEN`.

- Firmware health state (`struct bnxt_fw_health`) stores register descriptors, mapped offsets, reliability flags, polling intervals, wait windows, reset sequence register/value/delay arrays, heartbeat/reset counters, primary-function status, echo request data, and statistics such as arrests/discoveries. Reset code depends on register type decoding for BAR0/BAR1/GRC/PCI config writes.

- Link state (`struct bnxt_link_info`) stores firmware qcfg response snapshots, physical link status, duplex, pause, autoneg, requested flow control, advertised/supported speeds including PAM4/speeds2, force speeds, EEE, FEC, module status, PHY address/type/version, retry flags, and cached link state.

- Ring state is distributed across `rx_nr_rings`, `tx_nr_rings`, `tx_nr_rings_per_tc`, `tx_nr_rings_xdp`, `cp_nr_rings`, `bnapi[]`, RX/TX/CP ring structures, and `bp->hw_resc` reservations. Ring math is sensitive to shared vs split rings, XDP TX rings, traffic classes, RoCE/ULP reservations, P5 NQ accounting, aggregate rings, and Nitro A0 quirks.

- Filter state combines per-VNIC L2 filter arrays, user filter list, ntuple bitmap/hash tables, RCU hlist membership, software IDs, firmware validity bits, L2 filter refcounts, and RFS flow IDs. The code uses `ntp_fltr_lock`, RCU, and deferred service-work allocation/free paths.

- Queue-management replacement uses cloned `struct bnxt_rx_ring_info` memory supplied by netdev queue APIs. Start/stop paths transfer DMA/page-pool/XDP/RXBD state between live rings and queue memory while disabling direct recycling and NAPI at carefully ordered points.

## Dependencies

- HWRM request framework: `hwrm_req_init()`, `hwrm_req_hold()`, `hwrm_req_send()`, `hwrm_req_send_silent()`, `hwrm_req_drop()`, `hwrm_req_flags()`, `hwrm_req_timeout()`, `hwrm_req_dma_slice()`, and many `HWRM_*` command structures/constants.

- Linux networking APIs: `net_device`, `net_device_ops`, `netif_*` queue/carrier helpers, NAPI add/enable/disable/delete, netdev instance locking, ethtool RSS contexts, RFS/RPS, flow dissector, TC flower/mqprio, XDP metadata and XDP queue registration, queue-management ops, UDP tunnel offload, VLAN feature checking, rtnl stats, bridge link ops, and hwtstamp callbacks.

- PCI/MSI-X/PM/AER APIs: `pci_enable_device()`, BAR mapping/unmapping, DMA mask setup, MSI-X vector allocation/free, IRQ affinity notifier, TPH steering tags, PCI FLR, PCI power state/wakeup, save/restore state, and `pci_error_handlers`.

- Kernel synchronization: mutexes (`hwrm_cmd_lock`, `link_lock`, `auxdev_lock`), spin locks (`ntp_fltr_lock`, 32-bit doorbell lock), atomic/bit operations with memory barriers, RCU hlist traversal/freeing, timers, workqueues, delayed work, wait queues for SR-IOV configuration, and NAPI/netdev locks.

- Other bnxt modules provide major callees and integrations: HWRM resource helpers from earlier in `bnxt.c`, TX/RX datapath functions from earlier chunks, `bnxt_ethtool_ops`, PTP (`bnxt_ptp_*`, hwtstamp ops), DCB (`bnxt_dcb_*`), hwmon (`bnxt_hwmon_*`), devlink health (`bnxt_dl_*`, `bnxt_devlink_health_fw_report()`), TC flower (`bnxt_tc_*`), SR-IOV/VF reps (`bnxt_sriov_*`, `bnxt_vf_reps_*`), auxiliary ULP/RDMA helpers (`bnxt_ulp_*`, `bnxt_aux_devices_*`), and XDP (`bnxt_xdp*`).

## Risks And Edge Cases

- Firmware capability sequencing is fragile. Many later paths assume that version, qcaps, qcfg, context memory, health registers, and resource reservations have been established in the right phase. Probe, resume, firmware-reset reopen, and AER recovery each rerun slightly different subsets.

- Resource accounting spans firmware maximums, reserved resources, currently active ULP/RDMA allocations, dynamic MSI-X availability, traffic classes, XDP TX rings, aggregate rings, P5 NQs, and VF/PF differences. Off-by-one or stale-reservation bugs can disable default ring setup, RFS, RoCE headroom, or runtime ring changes.

- Firmware reset and close/open interleaving is high risk. `BNXT_STATE_IN_FW_RESET`, `BNXT_STATE_ABORT_ERR`, `BNXT_STATE_IN_SP_TASK`, and netdev locking prevent some races, but abort paths intentionally close the netdev and may leave firmware resources unavailable until a later reinit.

- Health-register reliability depends on BAR/GRC window mapping. `bnxt_inv_fw_health_reg()` marks GRC-backed status/reset counters unreliable when interface-down occurs, and recovery remapping differs depending on error-recovery capability.

- PTP reads require serialization with firmware reset via `ptp_lock` seqlock. Reset entry explicitly sets `BNXT_STATE_IN_FW_RESET` under the PTP seqlock when PTP is configured.

- Queue-management start/stop is delicate because it clones live RX ring state, moves page pools/XDP RXQ/ring DMA memory, reprograms HWRM rings, updates VNIC MRU across default and RSS-context VNICs, and only disables NAPI after HWRM ring-free completion can be processed.

- L2 filter retry on VFs handles `-ENODEV` when PF is unavailable, converting it to a deferred retry state. Other HWRM failures propagate and may leave partial filter counts that the function truncates.

- Promiscuous mode is intentionally rejected for untrusted VFs without default VLAN. This is enforced when programming the RX mask, so user-visible `IFF_PROMISC` may not fully match firmware state.

- Statistics reads race with close. `bnxt_get_stats64()` sets `BNXT_STATE_READ_STATS` before checking open state; close waits for this bit to clear through `bnxt_drv_busy()`.

- Interrupt/TPH cleanup must be symmetric. IRQ affinity notifiers, cpumasks, TPH ST entries, RFS CPU rmap, PCI TPH mode, and MSI-X vector table size can each leak or misprogram CPU steering if an intermediate request path fails.

- AER/DPC reset paths intentionally disable bus mastering and may rewrite BARs to zero before restoring state because firmware/device logic may lose BAR-latched state. These paths assume firmware can be polled back through health/HWRM after PCI recovery.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of context-memory setup. The definitions and earlier control flow for `bnxt_alloc_ctx_mem()`, backing-store qcaps/config helpers, context page table allocation, and `skip_rdma` inputs are in the preceding chunk.

- Datapath transmit/receive functions referenced by netdev ops and resets are outside this chunk or earlier in the file, including `bnxt_start_xmit`, poll variants, RX/TX ring allocation helpers, SKB/page-pool fill/free helpers, doorbell helpers, and completion processing.

- HWRM filter/VNIC/ring helper implementations used here mostly appear before line 9571, including L2/ntuple HWRM allocation, VNIC alloc/config/free, RSS programming, ring allocation/free, tunnel port allocation/free, coalescing, stat context allocation, and resource reservation details.

- PTP, hwtstamp, DCB, hwmon, devlink, TC flower, SR-IOV, VF-rep, auxdev/ULP, XDP, and ethtool symbols are declared in other driver files or earlier chunks. Their contracts are inferred here only from call sites and state mutations.

- Board tables, PCI IDs, module metadata, constants, macros, and structure definitions such as `struct bnxt`, `struct bnxt_fw_health`, `struct bnxt_link_info`, `struct bnxt_vnic_info`, ring structs, HWRM command structs, and `BNXT_*` feature/state bits are defined in headers or earlier file regions.

- `bnxt_fw_init_one()` is used by firmware reset and probe paths in this chunk, but its success depends on helpers outside this chunk such as MAC approval, qcfg interpretation, port stats allocation, ethtool setup, and context-memory cleanup.

## Chunk-Level Integration Notes

- This chunk is the main lifecycle owner for the driver. Earlier chunks provide lower-level datapath/resource primitives; this chunk composes them into Linux device operations and firmware/PCI lifecycle callbacks.

- The dominant control plane pattern is: query firmware capability, update `bp` cached state, reserve or allocate matching Linux/PCI resources, issue HWRM configuration, then expose capability through netdev/devlink/ethtool/TC/XDP APIs.

- Error handling generally unwinds local allocations and then relies on broader close/remove paths for full cleanup. Several firmware-error paths deliberately continue after warnings to keep the NIC usable with reduced capability.

- Most public/exported functions in this range are consumed by other bnxt modules for resource accounting, firmware recovery, stats, link, RSS/RFS, ring limits, WOL, and queue integration; they should be treated as internal driver APIs rather than generic kernel interfaces.

