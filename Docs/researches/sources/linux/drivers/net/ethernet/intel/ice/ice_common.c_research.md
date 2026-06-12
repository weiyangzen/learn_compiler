# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_common.c

## Purpose

`ice_common.c` is the central hardware and firmware common layer for the Intel ICE driver. It handles hardware initialization/deinitialization, reset sequencing, Admin Queue and Sideband Queue command wrappers, capability discovery/parsing, PHY/link configuration, Rx/Tx context packing, firmware scheduler queue operations, RSS configuration, CGU/DPLL and clock access, I2C/GPIO helpers, statistics accumulation, and reset replay support.

The file abstracts firmware Admin Queue opcodes and register-level context formats into C helpers used by the rest of the driver. Higher-level modules can request capabilities, configure queues, set PHY/FEC/flow-control policy, or access topology devices without hand-building firmware descriptors.

## Important APIs/Data Structures

- Initialization and reset: `ice_init_hw()`, `ice_deinit_hw()`, `ice_check_reset()`, `ice_reset()`, `ice_clear_pf_cfg()`, `ice_clear_pxe_mode()`.
- Admin Queue wrappers: `ice_aq_send_cmd()`, `ice_aq_get_fw_ver()`, `ice_aq_send_driver_ver()`, `ice_aq_q_shutdown()`, `ice_aq_list_caps()`, `ice_aq_alloc_free_res()`, `ice_aq_manage_mac_write()`.
- Resource helpers: `ice_acquire_res()`, `ice_release_res()`, `ice_alloc_hw_res()`, `ice_free_hw_res()`.
- Capability discovery: `ice_get_caps()`, `ice_discover_dev_caps()`, `ice_set_safe_mode_caps()`, plus local parsers for common, function, and device capabilities.
- Queue context helpers: `ice_write_rxq_ctx()`, `ice_read_rxq_ctx()`, `ice_pack_txq_ctx()`, `ice_read_txq_ctx()`, `ice_write_txq_ctx()`, `ice_pack_txtime_ctx()`.
- Link/PHY helpers: `ice_aq_get_phy_caps()`, `ice_aq_get_link_info()`, `ice_update_link_info()`, `ice_get_link_status()`, `ice_aq_set_phy_cfg()`, `ice_set_fc()`, `ice_cfg_phy_fc()`, `ice_cfg_phy_fec()`, `ice_caps_to_fc_mode()`, `ice_caps_to_fec_mode()`, `ice_get_link_speed_based_on_phy_type()`, `ice_update_phy_type()`.
- Queue scheduler helpers: `ice_ena_vsi_txq()`, `ice_dis_vsi_txq()`, `ice_cfg_vsi_lan()`, `ice_cfg_vsi_rdma()`, `ice_ena_vsi_rdma_qset()`, `ice_dis_vsi_rdma_qset()`, `ice_get_lan_q_ctx()`, `ice_aq_set_txtimeq()`, `ice_sched_query_elem()`.
- RSS helpers: `ice_aq_get_rss_lut()`, `ice_aq_set_rss_lut()`, `ice_aq_get_rss_key()`, `ice_aq_set_rss_key()`.
- Topology and device access: `ice_aq_get_netlist_node()`, netlist presence helpers, `ice_aq_sff_eeprom()`, `ice_aq_read_i2c()`, `ice_aq_write_i2c()`, `ice_get_pca9575_handle()`, `ice_read_pca9575_reg()`, `ice_aq_set_gpio()`, `ice_aq_get_gpio()`.
- CGU/DPLL/clock helpers: `ice_aq_get_cgu_abilities()`, input/output pin config helpers, DPLL status/config/priorities, `ice_read_cgu_reg()`, `ice_write_cgu_reg()`, recovered clock helpers.
- Other utilities: `ice_stat_update40()`, `ice_stat_update32()`, `ice_replay_vsi()`, `ice_replay_post()`, LLDP helpers, firmware feature gate helpers, sensor reading, FEC/equalization helpers.

Key data structures include `struct ice_hw`, `struct ice_port_info`, `struct ice_hw_dev_caps`, `struct ice_hw_func_caps`, `struct ice_hw_common_caps`, `struct ice_link_status`, `struct ice_aqc_get_phy_caps_data`, `struct ice_aqc_set_phy_cfg_data`, `struct ice_rlan_ctx`, `struct ice_tlan_ctx`, `struct ice_txtime_ctx`, `struct libie_aq_desc`, `struct ice_sq_cd`, `struct ice_q_ctx`, and firmware-specific `ice_aqc_*` command payloads.

## Control Flow

`ice_init_hw()` is the main initialization sequence. It sets MAC type from PCI IDs, records PF ID, performs a PF reset, determines interrupt granularities, creates control queues, initializes firmware logging, clears PF configuration and PXE mode, initializes NVM, discovers device/function capabilities, allocates and initializes `port_info`, reads initial switch and scheduler configuration, initializes scheduler state, queries PHY capabilities and link status, initializes filter management, reads the LAN MAC address, enables jumbo MAC frame size, allocates flow director counter resources, initializes hardware tables, initializes the tunnel lock and recipe reuse state, waits for PHY firmware loading, and records the PHY lane number. Error paths unwind filter management, scheduler state, `port_info`, and control queues in reverse order.

Reset handling is split between `ice_check_reset()`, `ice_pf_reset()`, and `ice_reset()`. `ice_check_reset()` waits for global device active state and reset-done bits. `ice_pf_reset()` either waits out an already-active global reset or sets `PFGEN_CTRL_PFSWR_M` and polls for completion. `ice_reset()` dispatches PF, core, and global reset requests, triggers global reset bits when needed, flushes MMIO writes, and waits for firmware readiness.

Admin Queue submission flows through `ice_aq_send_cmd()`. It blocks most commands behind `ice_global_cfg_lock_sw` while package/global configuration activity may be in progress, exempts selected package/topology commands, and delegates to `ice_sq_send_cmd_retry()`. The retry helper preserves descriptor/buffer state and retries selected busy-prone opcodes up to `ICE_SQ_SEND_MAX_EXECUTE` with `ICE_SQ_SEND_DELAY_TIME_MS` delays.

Capability discovery uses `ice_aq_list_caps()` to fetch device or function capability records into a 4 KB buffer, then parses them through `ice_parse_dev_caps()` or `ice_parse_func_caps()`. Common caps cover queues, MSI-X, RSS, DCB, RDMA, NVM update state, MTU, and reset/LAG/topology support. Device/function-specific parsers extract VF/VSI counts, 1588/PTP ownership, Flow Director sizing, sensor support, valid function maps, and NAC topology. `ice_set_safe_mode_caps()` overwrites these with a minimal one-queue/two-vector profile while preserving key identity and update fields.

Queue context programming uses packed field metadata tables. Rx contexts are packed from `struct ice_rlan_ctx` with `ice_pack_rxq_ctx()` and written directly to `QRX_CONTEXT` registers by `ice_write_rxq_ctx()`. Tx contexts are packed either into Admin Queue buffers for add-queue commands or into full hardware context buffers for direct read/write through `GLCOMM_QTX_CNTX_*`, protected by `adapter->txq_ctx_lock`. Tx time contexts are similarly packed for `ice_aq_set_txtimeq()`.

Link and PHY flows start with Admin Queue queries. `ice_aq_get_link_info()` sends get-link-status, updates old/current link status, media type, flow-control state, max frame size, FEC information, pacing, and LSE state. `ice_update_link_info()` refreshes link state and, when media is present, refreshes topology media PHY capabilities. `ice_get_link_status()` uses a cached `get_link_info` flag to avoid unnecessary AQ calls. PHY configuration flows copy current capabilities into a set-config structure, adjust FC/FEC/speed fields, and call `ice_aq_set_phy_cfg()`, which masks invalid capability bits and caches the resulting user PHY request.

Tx queue scheduler operations flow through firmware Admin Queue commands plus software scheduler tree updates. `ice_ena_vsi_txq()` validates scheduler readiness and VSI handle, finds a free queue parent, fills scheduler bandwidth sections, calls `ice_aq_add_lan_txq()`, records the returned TEID in the queue context, adds a scheduler leaf node, and replays queue bandwidth. `ice_dis_vsi_txq()` finds nodes by TEID, builds disable queue buffers, calls `ice_aq_dis_lan_txq()`, frees scheduler nodes, and invalidates software queue context. RDMA qset enable/disable mirrors this with RDMA queue set command formats.

Late utility flows provide hardware-adjacent services: RSS LUT/key get/set validates VSI handles and LUT sizes before AQ submission; CGU/DPLL helpers map simple get/set arguments into dedicated opcodes; I2C/GPIO helpers use topology handles and AQ descriptors; statistics helpers accumulate 32-bit and 40-bit counters across wraparound; replay helpers move filter rules into replay lists and restore RSS/filter/aggregator state after reset.

## Dependencies

The file includes `ice_common.h`, `ice_sched.h`, `ice_adminq_cmd.h`, `ice_flow.h`, `ice_ptp_hw.h`, and `<linux/packing.h>`. It relies on common ICE types and firmware command definitions, Linux packing helpers, register access macros, Linux memory allocation and synchronization primitives, xarrays, lists, debugfs, and libie Admin Queue/FW log infrastructure.

Major internal dependencies include NVM access (`ice_init_nvm()`, `ice_read_sr_word()`, `ice_get_pfa_module_tlv()`), switch/filter setup (`ice_get_initial_sw_cfg()`, `ice_init_def_sw_recp()`, `ice_replay_vsi_all_fltr()`), scheduler APIs (`ice_sched_*`), Flow Director resources, RSS replay, PTP/clock constants, and control queue primitives (`ice_create_all_ctrlq()`, `ice_sq_send_cmd()`, `ice_check_sq_alive()`).

The file also depends on firmware ABI details through `ice_aqc_*` structures, opcodes, status codes, and bit masks. Many helpers are thin wrappers around these command contracts and assume firmware returns little-endian fields in-place through direct descriptors or indirect buffers.

## Integration Points

Most ICE modules integrate with this file through `ice_common.h`. Probe and remove paths call `ice_init_hw()` and `ice_deinit_hw()`. Reset/rebuild paths call reset, replay, queue, and capability helpers. `ice_base.c` uses the Rx/Tx context and scheduler queue APIs to configure datapath rings. Link management, ethtool, DCB, LLDP, PTP, RDMA, SR-IOV, devlink, and sensor code consume the PHY, capabilities, scheduler, clock, and topology helpers.

The file is the main bridge to firmware. It converts driver requests into Admin Queue or Sideband Queue commands, enforces the software side of the global configuration lock, performs firmware API feature gating, and translates returned capability/link/topology data into `struct ice_hw` and `struct ice_port_info` state used across the driver.

It also bridges hardware register layouts and software structures through the context packing tables. This lets other modules work with field-oriented `struct ice_rlan_ctx`, `struct ice_tlan_ctx`, and `struct ice_txtime_ctx` instead of manually manipulating dense context bitfields.

## Risks

Initialization has a large unwind surface. Any newly added step in `ice_init_hw()` must be paired with the right reverse cleanup label, or failures can leak scheduler nodes, filter structures, control queues, MAC/filter resources, or hardware tables.

Admin Queue locking is subtle. Commands omitted from the exemption list may deadlock or block during package download; commands incorrectly exempted may run while firmware global configuration state is unstable. Retry logic only covers selected opcodes and only for `LIBIE_AQ_RC_EBUSY`.

Capability parsing depends on firmware-provided record semantics. Incorrect interpretation of `logical_id`, `phys_id`, and `number` fields can mis-size queues, MSI-X vectors, RSS tables, RDMA, PTP ownership, or Flow Director resources. Port-limited capability recalculation can force RDMA off on high-port-count configurations.

Context packing fields are high risk because bit widths and offsets must exactly match hardware. A mistake in `ice_rlan_ctx_fields`, `ice_tlan_ctx_fields`, or `ice_txtime_ctx_fields` can silently corrupt queue setup. Tx context hardware access is global to the adapter and correctly uses `txq_ctx_lock`; bypassing that lock elsewhere would risk cross-PF races.

PHY/link configuration has firmware-version and media-dependent branches. `ice_aq_set_phy_cfg()` masks invalid capability bits and treats `LIBIE_AQ_RC_EMODE` as non-fatal; changes here can alter user-visible link behavior. FEC auto handling also depends on link default override TLVs and default-report firmware support.

Scheduler queue enable/disable must keep firmware state, software `ice_q_ctx`, and scheduler tree nodes synchronized. A failure after firmware add but before software node insertion, or after firmware disable but before context invalidation, can leave replay/reset paths with stale TEIDs.

Topology, CGU, I2C, and GPIO helpers depend on adapter family, netlist contents, and firmware support. Some helpers return `-ENXIO` or `-EINVAL` for missing devices or unsupported sizes; callers need to treat absence differently from hard AQ failure.

## Test/Build Signals

Build coverage should include configurations for SR-IOV, DCB, RDMA (`CONFIG_INFINIBAND_IRDMA`), PTP, LLDP/DCB, XDP, and all supported ICE MAC families because many code paths are conditional on compile-time options or device IDs.

Probe/remove testing should verify `ice_init_hw()` and `ice_deinit_hw()` on supported adapters, including firmware with and without newer API gates. Failure injection around control queue creation, NVM init, capability discovery, scheduler init, PHY cap queries, filter management, MAC reads, and hardware table initialization should confirm clean unwinds.

Runtime signals include successful Admin Queue command submission under firmware busy conditions, reset completion, replay after reset, link status updates, flow-control/FEC changes, RSS LUT/key programming, Tx queue add/disable, RDMA qset setup when enabled, and stable statistics across counter wrap.

Hardware/firmware validation should watch for AQ status codes, reset timeouts, queue scheduler TEID leaks, incorrect link media reporting, unsupported topology access, and CGU/I2C/GPIO failures. Context read/write tests can compare packed/unpacked Rx and Tx fields where hardware allows inspection.
