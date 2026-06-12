# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_main.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d8a75ef90c38_0001: lines 1-9300
- chunk_f867543101f7_0002: lines 9301-16679

## Synthesized Findings

### chunk_d8a75ef90c38_0001 lines 1-9300

# Chunk Research: chunk_d8a75ef90c38_0001

Source path: `sources/linux/drivers/net/ethernet/intel/i40e/i40e_main.c`
Line range: 1-9300

## Scope

This chunk is the first, oversized portion of the Intel i40e Ethernet PF driver main source file. It covers module identity, PCI IDs, memory wrappers for shared code, generic resource allocation helpers, service scheduling, Tx timeout escalation, statistics collection, MAC/VLAN filter synchronization, RSS and queue-map setup, VLAN and PVID operations, Tx/Rx ring resource and HMC context programming, interrupt request/config/free paths, queue enable/disable sequencing, VSI quiesce/open/close flows, DCB and mqprio traffic-class reconfiguration, queue-channel and macvlan offload channels, tc flower cloud-filter offload, Flow Director/cloud-filter cleanup, netdev open/close entry points, and only the beginning of `i40e_do_reset()`.

The line range ends at line 9300 in the middle of `i40e_do_reset()`, after the global-reset branch has begun. The reset-dispatch behavior after the `I40E_GLGEN_RTRIG_GLOBR_MASK` write setup is outside this chunk.

## APIs and Entry Points

- Module and global declarations:
  - Defines `i40e_driver_name`, driver string/copyright text, `i40e_pci_tbl`, module metadata, the `debug` module parameter, and the global service workqueue pointer `i40e_wq`.
  - Includes Linux networking/XDP/tc headers plus local i40e headers and defines i40e tracepoints via `CREATE_TRACE_POINTS`.
  - Forward-declares later reset, rebuild, switch setup, interrupt setup, recovery, capabilities, FDIR, VEB bandwidth, and shutdown-mode helpers whose definitions are mostly outside this chunk.

- Shared-code memory and device helpers:
  - `i40e_hw_to_dev()`, `i40e_allocate_dma_mem()`, `i40e_free_dma_mem()`, `i40e_allocate_virt_mem()`, and `i40e_free_virt_mem()` adapt shared-code memory requests to Linux `dma_alloc_coherent()`, `dma_free_coherent()`, `kzalloc()`, and `kfree()`.

- Resource, service, stats, and timeout APIs:
  - `i40e_get_lump()` and `i40e_put_lump()` allocate/free contiguous slots in a generic `i40e_lump_tracking` pile. The FDIR VSI gets a special allocation from the last queue to avoid fragmenting `pf->qp_pile`.
  - `i40e_find_vsi_from_id()` scans PF VSIs by `vsi->id`.
  - `i40e_service_event_schedule()` queues `pf->service_task` unless the PF is down or reset recovery is pending, with recovery-mode exception.
  - `i40e_tx_timeout()` logs ring state, escalates recovery from PF reset to core reset to global reset, and finally marks the device/VSI down.
  - `i40e_get_vsi_stats_struct()`, `i40e_vsi_reset_stats()`, `i40e_pf_reset_stats()`, `i40e_update_eth_stats()`, `i40e_update_stats()`, and the static `i40e_update_vsi_stats()`/`i40e_update_pf_stats()` paths aggregate ring, VSI, VEB, and PF hardware counters with offset/rollover handling.

- MAC/VLAN filter APIs:
  - `i40e_count_all_filters()`, `i40e_count_active_filters()`, `i40e_find_mac()`, `i40e_is_vsi_in_vlan()`, `i40e_add_filter()`, `__i40e_del_filter()`, `i40e_add_mac_filter()`, and `i40e_del_mac_filter()` operate on `vsi->mac_filter_hash` and filter states such as `NEW`, `NEW_SYNC`, `ACTIVE`, `FAILED`, and `REMOVE`.
  - `i40e_set_mac()` is the netdev address-change callback. It updates the software address and filter set under `mac_filter_hash_lock`, then writes LAA/WOL MAC state for the main VSI.
  - `i40e_sync_vsi_filters()` is the main AdminQ synchronization engine for MAC/VLAN filters, broadcast promisc flags, overflow promiscuous fallback, `IFF_PROMISC`, and `IFF_ALLMULTI`.
  - `i40e_sync_filters_subtask()` drains the PF-wide MAC/VLAN sync pending bit across VSIs.

- RSS, queue mapping, VLAN, and PVID APIs:
  - `i40e_vsi_config_rss()` and `i40e_config_rss_aq()` program RSS key/LUT through AdminQ when RSS AQ capability is present.
  - `i40e_vsi_setup_queue_map_mqprio()` and `i40e_vsi_setup_queue_map()` prepare VSI queue maps for mqprio or DCB/default traffic classes.
  - `i40e_change_mtu()` validates MTU against RX buffer and XDP-fragment constraints, updates `netdev->mtu`, and reinitializes a running VSI.
  - `i40e_vlan_stripping_enable()`, `i40e_vlan_stripping_disable()`, `i40e_add_vlan_all_mac()`, `i40e_vsi_add_vlan()`, `i40e_rm_vlan_all_mac()`, `i40e_vsi_kill_vlan()`, `i40e_restore_vlan()`, `i40e_vsi_add_pvid()`, and `i40e_vsi_remove_pvid()` maintain VLAN filter membership, active VLAN bitmaps, and AQ VSI VLAN properties.

- Ring, queue, interrupt, and VSI lifecycle APIs:
  - `i40e_vsi_setup_tx_resources()`, `i40e_vsi_setup_rx_resources()`, and matching free helpers allocate/free descriptor resources for normal rings and XDP Tx rings.
  - `i40e_configure_tx_ring()` and `i40e_configure_rx_ring()` program HMC queue contexts, ring tails, XPS, ATR/PTP flags, AF_XDP pools, XDP RXQ info, RX buffer allocation, and build_skb mode.
  - `i40e_vsi_configure()`, `i40e_vsi_configure_tx()`, `i40e_vsi_configure_rx()`, and `i40e_vsi_config_dcb_rings()` prepare a VSI before it is started.
  - `i40e_vsi_configure_msix()`, `i40e_configure_msi_and_legacy()`, `i40e_enable_misc_int_causes()`, `i40e_irq_dynamic_disable_icr0()`, `i40e_irq_dynamic_enable_icr0()`, `i40e_msix_clean_rings()`, `i40e_intr()`, `i40e_vsi_request_irq()`, `i40e_vsi_disable_irq()`, `i40e_vsi_enable_irq()`, `i40e_vsi_free_irq()`, and `i40e_clear_interrupt_scheme()` manage queue and miscellaneous interrupts.
  - `i40e_control_wait_tx_q()`, `i40e_control_wait_rx_q()`, `i40e_vsi_start_rings()`, `i40e_vsi_stop_rings()`, `i40e_vsi_stop_rings_no_wait()`, and `i40e_vsi_wait_queues_disabled()` implement queue enable/disable sequencing and hardware wait loops.
  - `i40e_up()`, `i40e_down()`, `i40e_up_complete()`, `i40e_vsi_reinit_locked()`, `i40e_vsi_close()`, `i40e_quiesce_vsi()`, `i40e_unquiesce_vsi()`, `i40e_pf_quiesce_all_vsi()`, `i40e_pf_unquiesce_all_vsi()`, `i40e_open()`, `i40e_vsi_open()`, and `i40e_close()` are the visible VSI/netdev bring-up and teardown paths.

- DCB, mqprio, channels, macvlan, and cloud-filter APIs:
  - DCB helpers under `CONFIG_I40E_DCB` compute enabled TC maps, configure VSI/VEB bandwidth, suspend/resume port Tx, program DCB hardware, initialize PF DCB state, and reconfigure all affected VEBs/VSIs.
  - `i40e_set_bw_limit()`, `i40e_update_adq_vsi_queues()`, `i40e_vsi_config_tc()`, `i40e_veb_config_tc()`, and queue-channel helpers build TC/VSI queue-channel arrangements and bandwidth limits.
  - `i40e_fwd_add()` and `i40e_fwd_del()` are macvlan L2 forwarding offload callbacks backed by channel VSIs.
  - `i40e_setup_tc()` and `__i40e_setup_tc()` handle mqprio qdisc and tc block setup.
  - `i40e_add_del_cloud_filter()`, `i40e_add_del_cloud_filter_big_buf()`, `i40e_parse_cls_flower()`, `i40e_configure_clsflower()`, and `i40e_delete_clsflower()` translate tc flower offloads into i40e cloud-filter AdminQ commands.
  - `i40e_fdir_filter_exit()` and `i40e_cloud_filter_exit()` clean software FDIR/cloud-filter state and restore Flow Director sideband flags where applicable.

## Control Flow

- Initialization context in this chunk is mostly declaration and helper setup. The actual `pci_driver` probe/remove/module init paths are later in the file and outside this range.
- Normal netdev open flow is:
  1. `i40e_open()` rejects testing/bad EEPROM states, forces link up, then calls `i40e_vsi_open()`.
  2. `i40e_vsi_open()` allocates Tx/Rx descriptors, configures VSI filters/VLAN/DCB/ring contexts, requests IRQs, sets real queue counts, then calls `i40e_up_complete()`.
  3. `i40e_up_complete()` programs interrupt mode, starts Rx then Tx queues, clears `__I40E_VSI_DOWN`, enables NAPI/IRQs, starts netdev queues if link is up, restores FDIR SB filters for FDIR VSI, and schedules client service.
- Normal close/down flow is:
  1. `i40e_close()` calls `i40e_vsi_close()`.
  2. `i40e_vsi_close()` sets the VSI down and invokes `i40e_down()` if needed, frees IRQs and descriptor resources, resets cached netdev flags, and requests client service/reset notification.
  3. `i40e_down()` turns carrier/Tx off, disables IRQs, stops rings, optionally forces link down, disables NAPI, and cleans Tx/XDP/Rx rings.
- Filter synchronization is deferred:
  - Address/VLAN/netdev flag changes set `I40E_VSI_FLAG_FILTER_CHANGED` and `__I40E_MACVLAN_SYNC_PENDING`, then schedule the service task.
  - `i40e_sync_vsi_filters()` serializes per-VSI sync using `__I40E_VSI_SYNCING_FILTERS`, builds temporary add/delete lists under `mac_filter_hash_lock`, drops the lock while issuing AdminQ batches, then reconciles software filter states and promisc overflow state.
  - Broadcast filters are not sent through normal MAC filter add/delete arrays; they toggle VSI broadcast promiscuous settings.
- Interrupt flow is split by mode:
  - MSI-X queue interrupts use per-q-vector handlers that schedule NAPI.
  - MSI/legacy and MSI-X miscellaneous interrupts use `i40e_intr()`, which reads/updates `PFINT_ICR0`, masks causes, sets PF state bits for AdminQ, MDD, VFLR, reset, PTP, and critical errors, then schedules the service task and reenables ICR0 as appropriate.
- Queue/channel/TC reconfiguration quiesces live traffic:
  - MTU changes call `i40e_vsi_reinit_locked()`, which waits for `__I40E_CONFIG_BUSY`, downs and ups the VSI, then clears the busy bit.
  - DCB and mqprio changes quiesce VSIs, update hardware scheduler/VSI contexts, potentially create or remove channel VSIs, and unquiesce on success or reset/default TC config on failure.
  - `i40e_create_queue_channel()` may switch VEPA to VEB mode and trigger a PF reset before creating channel VSIs.
- Reset flow is only partially visible. `i40e_tx_timeout()`, DCB failures, interrupt critical events, channel setup, and `i40e_vsi_open()` failures can set reset request bits or call `i40e_do_reset()`. The actual reset decision tree is split at the chunk boundary.

## State and Data Model

- PF state is represented by bitfields in `pf->state` and `pf->flags`, including down/reset recovery, timeout recovery, AdminQ/MDD/VFLR events, DCB/TC/misc capabilities, promisc state, service requests, and port suspension.
- VSI state includes `vsi->state` bits, `vsi->flags`, queue counts, base queue/vector IDs, `tc_config`, RSS key/LUT pointers, active VLAN bitmap, PVID/VSI AQ info, FDIR/cloud/channel lists, macvlan forwarding bitmaps, and netdev link/speed cache.
- MAC filters live in `vsi->mac_filter_hash` and transition through software states before being reflected in firmware. `vsi->has_vlan_filter`, `active_filters`, and `promisc_threshold` summarize filter state for VLAN mode and overflow-promisc policy.
- Ring state spans software descriptors, DMA addresses, queue indices, q_vectors, DCB TC, AF_XDP pool association, XDP RXQ registration, tail MMIO pointers, HMC queue contexts, and per-ring stats protected by `u64_stats_sync`.
- Hardware stats are read from MMIO registers with first-read offsets and rollover handling because device counters are not reset by PF reset.
- DCB/mqprio/channel state is distributed across PF DCBX config, VSI TC queue maps, VEB/VSI bandwidth state, per-channel SEIDs, queue ownership (`ring->ch`), and TC-to-SEID maps.
- Cloud filters are held in `pf->cloud_filter_list` with cookie lookup and are mirrored to firmware through normal or big-buffer cloud-filter AQ commands.

## Dependencies

- Linux kernel networking, PCI, interrupt, NAPI, XDP/AF_XDP, tc flower, mqprio, VLAN, RCU, DMA, workqueue, timer/jiffies, and netpoll APIs.
- i40e shared-code and local driver APIs from `i40e.h`, `i40e_devids.h`, `i40e_diag.h`, `i40e_lan_hmc.h`, `i40e_virtchnl_pf.h`, `i40e_xsk.h`, and `i40e_trace.h`.
- AdminQ operations such as `i40e_aq_add_macvlan_v2()`, `i40e_aq_remove_macvlan_v2()`, `i40e_aq_update_vsi_params()`, `i40e_aq_set_rss_key()`, `i40e_aq_set_rss_lut()`, `i40e_aq_config_vsi_tc_bw()`, `i40e_aq_config_switch_comp_ets()`, cloud-filter AQ calls, port suspend/resume, PHY capability/config calls, and switch config calls.
- MMIO register definitions and helpers such as `rd32()`, `wr32()`, `rd64()`, `i40e_flush()`, `I40E_QTX_ENA()`, `I40E_QRX_ENA()`, `I40E_QINT_*`, `I40E_PFINT_*`, `I40E_GLV_*`, `I40E_GLPRT_*`, and `FIELD_GET/PREP`.
- Cross-file helpers for Tx/Rx descriptor allocation/free/cleaning, XDP/XSK zero-copy, FDIR programming, DCB hardware programming, AQ error conversion/stringification, PF/VSI iteration, capability queries, reset/rebuild, and client notifications.

## Risks

- The filter sync path drops `mac_filter_hash_lock` while issuing firmware commands, so correctness relies on temporary wrapper lists, filter states, `__I40E_VSI_SYNCING_FILTERS`, and rollback helpers. Mistakes here can leak filters, leave stale netdev address refcounts, or force persistent overflow promiscuous mode.
- Several hardware operations are best-effort with logged errors rather than hard failure, especially default MAC filter removal, promisc toggles, VLAN stripping changes, and some delete paths. Later code may continue with hardware/software state divergence.
- Queue enable/disable relies on polling hardware state bits. Timeout handling often escalates to reset; changing wait ordering can cause hangs, packet loss, or reset storms.
- XDP/AF_XDP setup has tight ordering requirements: XDP RXQ registration, mem-model registration, buffer allocation, pool association, and cleanup on failure must stay matched.
- DCB/mqprio/channel logic can quiesce interfaces, suspend port Tx, mutate queue maps, create/delete channel VSIs, and trigger PF resets. Partial failure paths reset TC config or free channels, but state is spread across PF, VSI, channel, ring, netdev, and firmware.
- `i40e_validate_mqprio_qopt()` converts byte rates to Mbit/s and compares aggregate max rate to link speed. Unit mistakes around `I40E_BW_MBPS_DIVISOR` and `I40E_BW_CREDIT_DIVISOR` would silently misprogram bandwidth limits.
- Cloud-filter support rejects many match shapes and disables/restores Flow Director sideband state in some paths. Unsupported masks or overlapping FDIR/cloud state can return errors after partially changing flags unless carefully audited.
- `i40e_hw_set_dcb_config()` appears to call `memcmp(&new_cfg, &old_cfg, sizeof(new_cfg))`, comparing pointer variables rather than the pointed-to configs. If intentional or fixed elsewhere should be verified; as written in this chunk it is a suspicious no-change check.
- `i40e_netpoll()` calls `i40e_intr(pf->pdev->irq, netdev)` in non-MSI-X mode, while `i40e_intr()` expects `data` to be a `struct i40e_pf *`. This may be guarded by build/config or historical code assumptions, but it is a visible type-risk in this chunk.
- The range ends mid-function inside reset dispatch, so any conclusions about reset sequencing are incomplete without the next chunk.

## Unresolved Cross-Chunk References

- `i40e_do_reset()` begins at line 9281 and continues past line 9300. The PF/core/global reset branches, locking behavior, and calls to `i40e_prep_for_reset()`, `i40e_reset_and_rebuild()`, `i40e_reset()`, or service scheduling must be resolved in the following chunk.
- Forward declarations at the top for reset/rebuild, switch setup, interrupt restoration, recovery mode, capabilities, FDIR setup, VEB bandwidth, and total-port-shutdown mode are not defined in this chunk or are only referenced here.
- The service task that consumes many state bits set in this chunk is outside the requested range, so AdminQ event, MDD, VFLR, reset, watchdog, and client-service follow-through are unresolved.
- Probe/remove/module init paths that allocate `pf`, initialize `i40e_wq`, register netdev ops, set `netdev_ops`, initialize lists/locks, and create the first VSI are outside this chunk.
- Many helpers used here are defined in other i40e files or later in this file, including descriptor allocation/free, XDP/XSK helpers, DCB hardware helpers, Flow Director input-set programming, AQ wrappers, capability queries, and VSI/VEB setup.


### chunk_f867543101f7_0002 lines 9301-16679

# Chunk Research: chunk_f867543101f7_0002

Source path: `sources/linux/drivers/net/ethernet/intel/i40e/i40e_main.c`
Line range: 9301-16679

## Scope

This chunk is the second and final slice of `i40e_main.c`. It begins in the middle of `i40e_do_reset()` and runs through driver module exit. The visible code covers reset handling, DCB LLDP events, AdminQ event dispatch, Flow Director recovery, link/watchdog service work, VSI/VEB allocation and reconstruction, interrupt scheme setup, RSS programming, netdev operation callbacks, XDP queue-pair control, PF switch setup, PCI probe/remove, suspend/resume, PCI error recovery, shutdown, and module registration.

The chunk is executable driver code rather than generated data. Most routines coordinate `struct i40e_pf`, `struct i40e_vsi`, `struct i40e_veb`, `struct i40e_hw`, Linux netdev state, PCI resources, firmware AdminQ commands, MMIO registers, timers/workqueues, and optional subsystems such as DCB, SR-IOV, PTP, iWARP, Flow Director, VMDq, XDP, AF_XDP, devlink, and UDP tunnel offload.

## APIs And Entry Points

Visible exported or non-static driver APIs include:

- `i40e_dcb_need_reconfig()` compares old/new DCBX config sections and decides whether a DCB reconfiguration is required.
- `i40e_do_reset_safe()` wraps `i40e_do_reset()` under `rtnl_lock()`.
- `i40e_get_current_fd_count()`, `i40e_get_global_fd_count()`, `i40e_get_current_atr_cnt()`, and `i40e_fdir_check_and_reenable()` expose Flow Director table/counter recovery helpers.
- `i40e_config_rss()`, `i40e_get_rss()`, `i40e_fill_rss_lut()`, and `i40e_reconfig_rss_queues()` configure or query RSS state through AdminQ or direct registers.
- `i40e_get_partition_bw_setting()` and `i40e_set_partition_bw_setting()` read/write partition bandwidth settings.
- `i40e_set_ntuple()` updates Flow Director sideband/n-tuple feature state and reports whether reset is needed.
- `i40e_queue_pair_disable()` and `i40e_queue_pair_enable()` disable/enable one queue pair, including IRQ, NAPI, ring, clean, and stats handling.
- `i40e_is_vsi_uplink_mode_veb()`, `i40e_vsi_setup()`, `i40e_vsi_release()`, `i40e_veb_release()`, `i40e_veb_setup()`, and `i40e_fetch_switch_configuration()` manage switch-tree software/hardware objects.
- `i40e_set_fec_in_flags()` maps firmware FEC bits into driver feature flags.

Major static callbacks and subsystem entry points include:

- Service and event workers: `i40e_service_task()`, `i40e_service_timer()`, `i40e_clean_adminq_subtask()`, `i40e_reset_subtask()`, `i40e_watchdog_subtask()`, `i40e_fdir_reinit_subtask()`, `i40e_handle_mdd_event()`, `i40e_handle_link_event()`, `i40e_handle_lan_overflow_event()`, and, under DCB, `i40e_handle_lldp_event()`.
- Reset/rebuild machinery: `i40e_prep_for_reset()`, `i40e_reset()`, `i40e_rebuild()`, `i40e_reset_and_rebuild()`, `i40e_handle_reset_warning()`, recovery-mode helpers, and switch/VSI/VEB reconstruction helpers.
- Resource setup helpers: `i40e_sw_init()`, `i40e_determine_queue_usage()`, `i40e_init_interrupt_scheme()`, `i40e_restore_interrupt_scheme()`, `i40e_setup_misc_vector()`, `i40e_setup_misc_vector_for_recovery_mode()`, `i40e_vsi_mem_alloc()`, `i40e_vsi_alloc_arrays()`, `i40e_alloc_rings()`, and q-vector allocation routines.
- Netdev callbacks via `i40e_netdev_ops`: open/close/transmit/stat/filter/MTU/VLAN/TC/VF/bridge/BPF/XDP/macvlan/PTP operations. Several callbacks are defined in earlier chunks or other files; this chunk defines feature, tunnel, FDB, bridge, XDP, and feature-check callbacks.
- PCI/module lifecycle: `i40e_probe()`, `i40e_remove()`, `i40e_shutdown()`, `i40e_suspend()`, `i40e_resume()`, PCI error handlers, `i40e_init_module()`, and `i40e_exit_module()`.

## Control Flow

The visible start of `i40e_do_reset()` handles reset requests in priority order. Global and core reset requests write `I40E_GLGEN_RTRIG`; PF reset requests call `i40e_handle_reset_warning()`; PF reset-and-rebuild prepares and rebuilds with `reinit=true`; VSI reinit/down requests iterate VSIs and call `i40e_vsi_reinit_locked()` or `i40e_down()`.

AdminQ event processing is centralized in `i40e_clean_adminq_subtask()`. It clears ARQ/ASQ error bits, allocates an event buffer, drains up to `I40E_AQ_WORK_LIMIT` events, dispatches known opcodes to link handling, VF message processing, DCB LLDP handling, LAN overflow VF reset handling, and NVM completion logging, then reenables AdminQ interrupts.

The periodic service path is `i40e_service_timer()` -> `i40e_service_event_schedule()` -> `i40e_service_task()`. The task skips work during reset recovery or suspend, serializes via `__I40E_SERVICE_SCHED`, runs recovery/filter/reset/MDD/VFLR/watchdog/FDIR/client subtasks in normal mode, limits recovery mode to reset/AdminQ work, clears the scheduling bit, and reschedules if a timer period elapsed or pending bits remain.

Reset recovery flows through `i40e_prep_for_reset()`, `i40e_reset()`, and `i40e_rebuild()`. Preparation notifies VFs, quiesces VSIs, clears XPS state, zeros VSI SEIDs, shuts down AdminQ/HMC, and saves PTP time. Rebuild restores AdminQ, OEM version, capabilities, HMC, DCB settings, PF switch state, link interrupt masks, VEB/VSI topology, cloud/channel filters, MSS workaround, misc IRQs, flow-control drop filter, VSI traffic, promiscuous state, VFs, and firmware driver version. Recovery-mode rebuild is a reduced path that restores only enough capability and interrupt state to keep minimal management functional.

VSI setup begins with uplink/VEB resolution in `i40e_vsi_setup()`, allocates a `struct i40e_vsi`, reserves queue lumps, issues `i40e_add_vsi()`, configures netdev/devlink where needed, registers the netdev, allocates q-vectors and rings, maps rings to vectors, and optionally configures VMDq RSS. Release reverses this: unregister/close netdev, disable IRQs, delete filters, sync deletions, delete hardware element, free q-vectors/netdev/rings/VSI, and potentially release an empty parent VEB.

Probe is the main initialization sequence. It enables PCI memory and DMA, requests BARs, allocates PF state, maps MMIO, initializes hardware identity and AQ locks, handles early reset/recovery detection, initializes shared code/AdminQ, verifies NVM, discovers capabilities, initializes software state, optionally enters recovery-mode setup, initializes HMC, DCB, timer/work, WoL, queue and interrupt schemes, UDP tunnel offload, VSI table, PF switch, FDIR VSI, link interrupt masks, MDD rate limiting, MSS workaround, misc vector, SR-IOV resources, iWARP vector/client registration, firmware version reporting, PCI link reporting, PHY/FEC state, MAC frame size, flow-control drop filter, feature logging, and devlink registration.

Remove/shutdown/suspend paths stop service activity, close client state, quiesce/reset hardware, tear down FDIR/cloud/VFs/VEBs/VSIs/HMC/AdminQ/interrupts, unregister devlink, unmap MMIO, free PF resources, release PCI regions, and disable the PCI device. Resume and PCI error recovery reacquire interrupts, reset/rebuild, and restart the service timer.

## State And Data Effects

- PF state bits gate nearly every path: `__I40E_DOWN`, `__I40E_SUSPENDED`, `__I40E_CONFIG_BUSY`, `__I40E_RESET_RECOVERY_PENDING`, `__I40E_RESET_FAILED`, `__I40E_RECOVERY_MODE`, `__I40E_IN_REMOVE`, `__I40E_SERVICE_SCHED`, AdminQ/MDD/VFLR pending bits, and Flow Director auto-disable/flush bits.
- PF feature flags are initialized and pruned based on hardware capabilities and resource availability: MSI/MSI-X, RSS, DCB, SR-IOV, FDIR ATR/SB, VMDq, iWARP, MFP, PTP, VEPA/VEB mode, WoL, FEC, total-port-shutdown, and link-down-on-close.
- MMIO and firmware AdminQ writes update reset triggers, RSS HENA/LUT/key registers, interrupt enable/dynamic-control registers, queue enable state, PF switch/bridge settings, MAC loopback, UDP tunnel filters, NVM/OEM metadata, MAC frame size, WoL registers, and Flow Director table control.
- VSI state includes queue counts, descriptors, ring/q-vector arrays, XDP program pointer, AF_XDP zero-copy bitmap, RSS user key/LUT, filter hash entries, TC config, netdev pointer/registration status, SEID/ID/uplink, VEB ownership, and queue/vector lump allocations.
- VEB state includes SEID/uplink, bridge mode, bandwidth data, enabled traffic classes, stats index, and `pf->veb[]` membership.
- Reset/rebuild intentionally invalidates hardware SEIDs and reconstructs them from local VSI/VEB topology; filters and cloud/channel state are marked for replay rather than assumed to persist across reset.
- Service timer/workqueue and interrupt allocation are mutable lifecycle state. `i40e_init_module()` creates the global workqueue and registers the PCI driver; `i40e_exit_module()` unregisters and destroys global debug/client/workqueue state.

## Dependencies

- Linux core subsystems: PCI driver and error recovery APIs, PM callbacks, workqueues/timers, rtnl locking, netdev registration and operations, NAPI, XDP/BPF/AF_XDP, UDP tunnel offload, devlink, VLAN/macvlan/FDB/bridge netlink, DMA/MMIO, IRQ/MSI/MSI-X, RCU, ratelimiting, and ethtool/PTP hooks.
- i40e shared-code and firmware APIs: AdminQ commands such as capability discovery, switch/VSI/VEB operations, DCB config, RSS key/LUT, UDP tunnel add/delete, partition bandwidth, PHY capabilities/int masks, MAC loopback/config/address writes, NVM reads, HMC init/config/shutdown, PF reset, and filter-control setup.
- i40e internal modules outside this chunk provide many callees: queue open/close/configuration, interrupt handlers, filter sync, VLAN handling, VF/SR-IOV control, cloud filters, Flow Director filter restore/exit, PTP, client/iWARP integration, devlink, DCB netlink, XSK support, TC offload, ethtool ops, debugfs, and low-level ring cleanup.
- Compile-time conditionals change behavior under `CONFIG_I40E_DCB`, `CONFIG_PCI_IOV`, and `CONFIG_NET_POLL_CONTROLLER`.
- The chunk depends on definitions from headers and earlier file sections for PF/VSI/VEB structs, state/flag bit numbers, macros such as `i40e_pf_for_each_vsi`, helper prototypes, PCI ID table, driver strings, workqueue pointer, and the start of `i40e_do_reset()`.

## Risks And Invariants

- Locking is central. Several paths require RTNL (`i40e_do_reset_safe()`, RSS queue reconfig, bridge setlink, reset/rebuild when `lock_acquired` is false), while VSI/VEB array mutation requires `pf->switch_mutex`, filter hashes use `mac_filter_hash_lock`, and queue-pair reconfiguration serializes through `__I40E_CONFIG_BUSY`.
- `i40e_queue_pair_disable()` sets `__I40E_CONFIG_BUSY` but does not call `i40e_exit_busy_conf()` before returning; the paired enable path clears it. Callers must treat disable/enable as a coupled sequence or future queue config can remain blocked.
- Reset and remove interlock via `__I40E_RESET_RECOVERY_PENDING` and `__I40E_IN_REMOVE`. Missing these checks risks rebuilding while removal is freeing resources.
- Resource accounting uses lump trackers for queues and IRQ vectors. Every successful `i40e_get_lump()` must be matched by an appropriate `i40e_put_lump()` on failure or release, and XDP mode changes double queue-pair allocation needs.
- MSI-X fallback aggressively disables features. Code that assumes RSS/DCB/SR-IOV/FDIR/VMDq/iWARP remains enabled after `i40e_init_interrupt_scheme()` can be wrong.
- Hardware SEIDs are volatile across reset. Local topology (`uplink_seid`, `veb_idx`, VEB ownership) must be valid before rebuild, or `i40e_reconstitute_veb()`/`i40e_add_vsi()` can rebuild an incomplete switch.
- Flow Director counters and software filter lists must stay synchronized. `i40e_delete_invalid_filter()` manually decrements per-flow counters and has a visible SCTP IPv6 case that decrements `fd_udp6_filter_cnt`, which deserves cross-checking with surrounding FDIR accounting.
- The `i40e_veb_release()` local owner pointer is only assigned if a VEB-owner VSI is found. The preceding `n` checks are intended to guarantee this for regular VEBs; any topology corruption could make that assumption unsafe.
- Probe unwind labels free partially initialized resources. Adding new allocations in probe requires placing cleanup in the correct label range, especially across recovery-mode and normal-mode split paths.
- XDP setup swaps `vsi->xdp_prog`, may reset rings, updates ring program pointers, and then drops the old BPF reference. Error handling after the `xchg()` path must preserve consistent program/ring state.
- AdminQ event handling allocates a fixed buffer and reuses it across events; opcode handlers must respect `event.msg_len` and not retain the transient buffer.

## Unresolved Cross-Chunk References

- The chunk begins inside `i40e_do_reset()`; the function signature and first branches start before line 9301 and must be read from the previous chunk for the full reset priority order.
- Many netdev ops in `i40e_netdev_ops` are implemented before this range or in other files, including open/close/xmit/stats/filter/MTU/VLAN/TC/VF/PTP/XDP-xmit/XSK and forwarding callbacks.
- Low-level queue, interrupt, filter, VF, PTP, client/iWARP, devlink, DCB, XSK, cloud filter, and shared-code/AdminQ helpers are referenced but not defined in this chunk.
- Struct field semantics for `struct i40e_pf`, `struct i40e_vsi`, `struct i40e_veb`, `struct i40e_hw`, ring/q-vector objects, and state/flag bit positions require corresponding headers.
- The exact caller contracts for `i40e_queue_pair_disable()`/`i40e_queue_pair_enable()` and XDP setup are outside this chunk and should be checked before changing busy-state or reset behavior.
- The final per-file report must merge this with earlier chunks to capture pre-9301 initialization helpers, filter code, queue operations, IRQ handlers, statistics, and the full beginning of reset handling.

