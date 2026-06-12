# Research: sources/linux/drivers/net/wireless/ath/ath12k/wmi.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ce741f7be07b_0001: lines 1-8860
- chunk_ba83ee87d56a_0002: lines 8861-11314

## Synthesized Findings

### chunk_ce741f7be07b_0001 lines 1-8860

# Chunk Research: chunk_ce741f7be07b_0001

Source: `sources/linux/drivers/net/wireless/ath/ath12k/wmi.c`
Line range: 1-8860

## Scope

This chunk contains the main ath12k WMI TLV implementation through most command builders, firmware service-ready parsing, capability extraction, regulatory event conversion, management/scan/event handling, and firmware stats parsing/dumping. It stops in the middle of `ath12k_probe_resp_tx_status_event()`, so later WMI event dispatch, WoW/PNO/offload commands, MLO teardown/setup tail, TPC stats, attach/connect/detach, and the remainder of probe-response status handling are outside this chunk.

## APIs And Entry Points

### TLV and transport primitives

- `ath12k_wmi_tlv_hdr()` and `ath12k_wmi_tlv_cmd_hdr()` encode WMI TLV headers.
- `ath12k_wmi_tlv_iter()`, `ath12k_wmi_tlv_parse()`, and `ath12k_wmi_tlv_parse_alloc()` validate TLV boundaries/minimum lengths and expose tag-indexed payload pointers.
- `ath12k_wmi_alloc_skb()` allocates 4-byte-aligned WMI buffers with HTC headroom and zeroed payload.
- `ath12k_wmi_cmd_send_nowait()` prepends `struct wmi_cmd_hdr` and submits over HTC; `ath12k_wmi_cmd_send()` waits for TX credits and maps crash flush to `-ESHUTDOWN`.

### Command builders

The chunk exports many command helpers that allocate WMI skbs, populate little-endian firmware command structs, append nested array/struct TLVs, call `ath12k_wmi_cmd_send()`, and free the skb only on send failure. Major groups:

- Management TX and stats: `ath12k_wmi_mgmt_send()`, `ath12k_wmi_send_stats_request_cmd()`.
- VDEV lifecycle/config: `ath12k_wmi_vdev_create()`, `ath12k_wmi_vdev_delete()`, `ath12k_wmi_vdev_stop()`, `ath12k_wmi_vdev_down()`, `ath12k_wmi_vdev_start()`, `ath12k_wmi_vdev_up()`, `ath12k_wmi_vdev_set_param_cmd()`.
- Peer lifecycle/association/block-ack: `ath12k_wmi_send_peer_create_cmd()`, `ath12k_wmi_send_peer_delete_cmd()`, `ath12k_wmi_set_peer_param()`, `ath12k_wmi_send_peer_flush_tids_cmd()`, `ath12k_wmi_peer_rx_reorder_queue_setup()`, `ath12k_wmi_rx_reord_queue_remove()`, `ath12k_wmi_send_peer_assoc_cmd()`, `ath12k_wmi_delba_send()`, `ath12k_wmi_addba_set_resp()`, `ath12k_wmi_addba_send()`, `ath12k_wmi_addba_clear_resp()`.
- PDEV/regulatory/power/thermal: `ath12k_wmi_send_pdev_set_regdomain()`, `ath12k_wmi_pdev_set_param()`, `ath12k_wmi_pdev_set_ps_mode()`, `ath12k_wmi_pdev_suspend()`, `ath12k_wmi_pdev_resume()`, `ath12k_wmi_pdev_bss_chan_info_request()`, `ath12k_wmi_send_pdev_temperature_cmd()`, country/11d helpers.
- Beacon/probe/FILS/P2P: `ath12k_wmi_send_bcn_offload_control_cmd()`, `ath12k_wmi_p2p_go_bcn_ie()`, `ath12k_wmi_bcn_tmpl()`, `ath12k_wmi_fils_discovery_tmpl()`, `ath12k_wmi_probe_resp_tmpl()`, `ath12k_wmi_fils_discovery()`.
- Scan/channel/WMM/DFS/spectral/direct-buffer: `ath12k_wmi_start_scan_init()`, `ath12k_wmi_send_scan_start_cmd()`, `ath12k_wmi_send_scan_stop_cmd()`, `ath12k_wmi_send_scan_chan_list_cmd()`, `ath12k_wmi_send_wmm_update_cmd()`, `ath12k_wmi_send_dfs_phyerr_offload_enable_cmd()`, spectral config/enable, `ath12k_wmi_pdev_dma_ring_cfg()`.
- BIOS/ACPI SAR/GEO: `ath12k_wmi_set_bios_cmd()`, `ath12k_wmi_set_bios_sar_cmd()`, `ath12k_wmi_set_bios_geo_cmd()`.
- HE/EHT spatial reuse/BSS color/TWT: TWT enable/disable, OBSS PD/SRG bitmap helpers, OBSS color config/change helpers.
- Init path: `ath12k_wmi_cmd_init()` builds resource/config/memory/band-to-MAC parameters and sends `WMI_INIT_CMDID`.

Several command builders include MLO-specific TLVs: management TX can send link-agnostic MLO metadata, VDEV create/start include MLD/partner-link parameters, peer create/assoc include MLO peer flags, MLD address, logical link indexes, partner links, EMLSR delays/timeouts, and EHT MCS arrays.

### Event parsers and handlers

The chunk handles service-ready, unified-ready, vdev/peer completions, management RX/TX completion, scan, regulatory, stats, CSA/radar, thermal, FILS, and the start of probe response TX-status events. Common pattern is TLV parse, copy/convert event payload, find `ath12k`/`arvif` under RCU or locks, mutate driver state, then complete waiters or notify mac80211/cfg80211.

Important handlers include:

- `ath12k_service_ready_event()`, `ath12k_service_ready_ext_event()`, `ath12k_service_ready_ext2_event()`.
- `ath12k_ready_event()`.
- `ath12k_peer_delete_resp_event()`, `ath12k_vdev_delete_resp_event()`, `ath12k_vdev_start_resp_event()`, `ath12k_vdev_stopped_event()`, `ath12k_vdev_install_key_compl_event()`, `ath12k_peer_assoc_conf_event()`.
- `ath12k_mgmt_rx_event()`, `ath12k_mgmt_tx_compl_event()`.
- `ath12k_scan_event()`, plus scan-state helpers.
- `ath12k_reg_11d_new_cc_event()`, `ath12k_reg_chan_list_event()`.
- `ath12k_chan_info_event()`, `ath12k_pdev_bss_chan_info_event()`.
- `ath12k_update_stats_event()`, `ath12k_pdev_ctl_failsafe_check_event()`, CSA/radar/temperature/FILS handlers.

## Control Flow

### Initialization and capability discovery

1. Firmware sends `SERVICE_READY`, which is parsed by `ath12k_service_ready_event()`.
2. Base target capabilities are copied into `ab->target_caps`, and service bitmap words are copied into `ab->wmi_ab.svc_map`.
3. `SERVICE_READY_EXT` parsing chooses a preferred hardware mode, records HW/MAC/PHY/regulatory capability TLVs, populates `ab->pdevs`, `ab->fw_pdev`, `ab->hal_reg_cap`, service extension MAC/PHY frequency metadata, and direct-buffer ring caps.
4. If firmware advertises EXT2, completion is deferred until `SERVICE_READY_EXT2`; otherwise `service_ready` is completed after EXT.
5. `SERVICE_READY_EXT2` records peer metadata version, EHT/MLD/EML caps, optional DBS/SBS ranges, direct-buffer caps, and updates `ab->wmi_ab.hw_mode_info`.
6. `ath12k_ready_event()` parses READY, stores init status, base MAC address, pktlog checksum, optional per-pdev MAC addresses, sets `ab->wmi_ready`, and completes `unified_ready`.
7. `ath12k_wmi_cmd_init()` later builds and sends the resource/memory/band-to-MAC initialization command.

### Command send path

Command helpers compute exact payload lengths, align byte arrays to 4 bytes, encode TLV headers, fill command fields with `cpu_to_le32()`/`cpu_to_le64()` or bit encoders, append array TLVs in firmware-defined order, and send over the per-pdev WMI endpoint. Most functions return allocation failure or send failure directly. On send failure they log and free the skb; on success ownership moves to HTC.

### Scan and management flow

Scan start initializes defaults, copies event-subscription/control flags, adds channel/SSID/BSSID/extra-IE/hint TLVs, and sends `WMI_START_SCAN_CMDID`. Scan events are routed by vdev id, with special handling for cancelled scans where the vdev may already be gone; state transitions are guarded by `ar->data_lock`. Management RX rewrites the skb to contain only the frame payload, fills mac80211 RX status, filters CAC/decrypt/CRC failures, handles PMF protected-bit quirks, updates beacon handling, and calls `ieee80211_rx_ni()`. Management TX completion removes the skb from `ar->txmgmt_idr`, unmaps DMA, reports ACK/no-ACK status to mac80211, and wakes waiters when pending management TX drains.

### Regulatory flow

Regulatory channel-list events are parsed from extended WMI regulatory TLVs into `struct ath12k_reg_info`. The parser validates 2/5/6 GHz rule counts, converts each firmware rule into host rules, drops bogus 6 GHz entries that firmware may include in the 5 GHz rule list, stores AP/client 6 GHz rule/domain variants, and passes valid results through `ath12k_reg_validate_reg_info()` and `ath12k_reg_handle_chan_list()`. 11d country events update `ab->new_alpha2`, reset per-radio 11d state, complete per-radio 11d scan waiters, and queue `update_11d_work`.

### Stats flow

Stats requests use `ath12k_wmi_send_stats_request_cmd()`. `ath12k_update_stats_event()` parses WMI stats TLVs into temporary lists of pdev/vdev/beacon stats or RSSI-per-chain updates, then splices them into `ar->fw_stats`, updates station RSSI fields when matching BSSID state exists, and completes `fw_stats_done`/`fw_stats_complete`. `ath12k_wmi_fw_stats_dump()` renders selected stats lists into a caller-provided text buffer under `ar->data_lock`.

## State Mutations

- `ab->target_caps`, `ab->wmi_ab.svc_map`, `ab->wmi_ab.svc_ext_info`, `ab->wmi_ab.hw_mode_info`, `ab->wmi_ab.preferred_hw_mode`, `ab->wmi_ab.sbs_lower_band_end_freq`, `ab->wmi_ab.dp_peer_meta_data_ver`.
- `ab->num_radios`, `ab->pdevs[]`, `ab->pdevs_macaddr_valid`, `ab->fw_pdev[]`, `ab->fw_pdev_count`, `ab->hal_reg_cap[]`, `ab->db_caps`, `ab->num_db_cap`, `ab->reg_info[]`, `ab->new_alpha2`, `ab->wmi_ready`, `ab->wlan_init_status`, `ab->pktlog_defs_checksum`.
- Per-radio `ar` state: scan state/channel/completions, `state_11d`, `last_wmi_vdev_start_status`, `max_allowed_tx_power`, install-key status, fw stats lists/completions, `survey[]`, management TX IDR/pending counter, beacon/CSA counters, thermal notifications.
- Per-link state: `arvif` beacon countdown, beacon TX work, BSS color collision notification, station RSSI/chain signal updates through `arsta`.

Synchronization uses completions (`service_ready`, `unified_ready`, vdev/peer/key/stats/regd/11d waiters), RCU read-side lookups, `ar->data_lock`, `ab->base_lock`, `ar->txmgmt_idr_lock`, wait queues for WMI TX credits and management TX drain, and workqueue dispatch for 11d updates.

## Dependencies

- Kernel networking/mac80211/cfg80211 APIs: `ieee80211_rx_ni()`, `ieee80211_tx_status_irqsafe()`, channel/radar/CSA/BSS color helpers, vif/station/channel structures.
- ath12k local subsystems: HTC transport (`ath12k_htc_send()`, `ath12k_htc_alloc_skb()`), MAC lookup/state helpers, regulatory validation/building, peer lookup, debug/testmode, direct-buffer ring handling, thermal handling, firmware stats cleanup.
- WMI ABI definitions, tags, command IDs, bit masks, command/event structures, and resource config types from ath12k headers, especially `wmi.h` and related core/hw/mac/reg definitions.
- Firmware behavior: TLV ordering for repeated `WMI_TAG_ARRAY_STRUCT`, service bitmaps, hardware-mode capability layout, pdev id mapping, regulatory rule ordering, MLO/EHT capability semantics, and event completion ordering.

## Risks And Edge Cases

- TLV parsing protects top-level lengths with policy minimums, but many repeated-array parsers depend on firmware TLV order rather than explicit tag differentiation. A firmware ABI reorder could silently map later arrays to wrong semantic slots.
- Some command length calculations depend on caller-provided counts (`num_partner_links`, MCS counts, SSID/BSSID/hint counts, channel count). Most paths do not visibly cap every count in this chunk, so correctness depends on upstream validation and max WMI message checks.
- `ath12k_wmi_set_bios_cmd()` logs send errors but returns `0` unconditionally, unlike the SAR/GEO variants. Callers may miss failures.
- `ath12k_wmi_send_scan_start_cmd()` appears to copy hint BSSID addresses with source/destination reversed (`ether_addr_copy(&arg->hint_bssid[i].bssid.addr[0], &hint_bssid->bssid.addr[0])`), which would leave the WMI buffer unset and mutate the input argument.
- Several event pull helpers copy pointer fields from parsed TLV memory into output structs, then free the tag table but not the skb data. This is safe only while the skb remains alive and consumers do not retain those pointers beyond handler scope.
- Regulatory parser allocates multiple rule arrays. On allocation failure after earlier arrays are allocated, this function returns without locally freeing all previously allocated rule arrays; cleanup must be provided by the caller path or this risks leaks.
- Firmware stats parsing allocates per-entry list nodes with `GFP_ATOMIC`; allocation failures are skipped, causing partial stats without a hard failure.
- Management RX mutates skb layout in place after validating `buf_len`; future users must know the skb now starts at the management frame, not the original WMI event.
- Scan and completion handlers assume vdev/pdev lookup under RCU remains valid until completions are signaled; teardown races are handled in some scan paths but remain an important cross-module contract.
- Hardware mode frequency-range derivation is limited to `MAX_RADIOS` and has explicit “more than two not supported” behavior in some SBS/DBS logic.

## Unresolved Cross-Chunk References

- `ath12k_probe_resp_tx_status_event()` begins at the end of this chunk and continues after line 8860. Its parse failure path, status handling, and caller dispatch are not visible here.
- Main WMI RX dispatch (`ath12k_wmi_op_rx()`), event switch tables, HTC service connection, attach/detach/connect functions, and many later command helpers are outside this chunk, so the exact event-to-handler mapping and lifetime of `skb` for every handler must be confirmed in the next chunk.
- Later WoW/PNO/ARP/NS/GTK/MLO/TPC helpers are referenced by shared structures, service flags, and stats state but are not covered here.
- Definitions for WMI structs, tags, command IDs, resource config defaults, `ath12k_wmi_mac_phy_get_pdev_id()`, capability bit helpers, and `ath12k_wmi_caps_ext_get_pdev_id()` are outside this file/chunk and must be checked in headers for ABI-level validation.
- Regulatory cleanup ownership for partially allocated `ath12k_reg_info` rule arrays depends on `ath12k_reg_reset_reg_info()` outside this chunk.
- The WMI command functions are exported by normal C linkage but this chunk does not show all callers; mac/reg/peer/debugfs/testmode callsites need separate per-file research to confirm preconditions.


### chunk_ba83ee87d56a_0002 lines 8861-11314

# Chunk Research: chunk_ba83ee87d56a_0002

Source path: `sources/linux/drivers/net/wireless/ath/ath12k/wmi.c`
Line range: 8861-11314

## Scope

This chunk covers the tail of the offloaded probe-response TX status event handler, a large block of WMI event handlers and event parsers, the central WMI RX dispatcher, WMI/HTC attach and connect helpers, and several command builders for unit-test radar simulation, TPC stats, hardware data filtering, WoW, GTK rekey offload, STA keepalive, MLO, 6 GHz TPC power, and MLO link active control.

Most code in this range either parses firmware-originated WMI TLVs from an RX `sk_buff` or constructs firmware-bound TLV command buffers with `ath12k_wmi_alloc_skb()`, endian conversion helpers, and `ath12k_wmi_cmd_send()`. The chunk is not a standalone subsystem: it depends heavily on WMI tag/cmd/event definitions, ath12k MAC object lookup helpers, completions initialized elsewhere, and event/request state owned by neighboring code.

## APIs And Entry Points

- Event handlers visible in this chunk:
  - `ath12k_wmi_p2p_noa_event()` parses `WMI_TAG_P2P_NOA_EVENT` and `WMI_TAG_P2P_NOA_INFO`, looks up `struct ath12k` by vdev id under RCU, and forwards NoA data to `ath12k_p2p_noa_update_by_vdev_id()`.
  - `ath12k_rfkill_state_change_event()` parses `WMI_TAG_RFKILL_EVENT`, updates `ab->rfkill_radio_on` under `ab->base_lock`, and queues `ab->rfkill_work`.
  - `ath12k_wmi_diag_event()` emits raw diagnostic payloads through `trace_ath12k_wmi_diag()`.
  - `ath12k_wmi_twt_enable_event()` and `ath12k_wmi_twt_disable_event()` parse TWT completion events and log pdev/status.
  - `ath12k_wmi_event_wow_wakeup_host()` iterates WoW wakeup event TLVs and completes `ab->wow.wakeup_completed`.
  - `ath12k_wmi_gtk_offload_status_event()` parses GTK offload status, finds the link vif by vdev id, updates replay-counter state, converts the counter to big endian, and calls `ieee80211_gtk_rekey_notify()`.
  - `ath12k_wmi_event_mlo_setup_complete()` parses MLO setup status, finds an `ar` by pdev id, stores `ar->mlo_setup_status`, and completes `ar->mlo_setup_done`.
  - `ath12k_wmi_event_teardown_complete()` validates and frees the MLO teardown complete event but otherwise ignores its contents.
  - `ath12k_wmi_process_tpc_stats()` is active only under `CONFIG_ATH12K_DEBUGFS`; it parses HALPHY control path/TPC stats event sequences into `ar->debug.tpc_stats`.
  - `ath12k_wmi_rssi_dbm_conversion_params_info_event()` parses RSSI/noise-floor conversion data and updates `ar->rssi_info`.
- RX dispatcher:
  - `ath12k_wmi_op_rx()` strips the WMI command header, switches on `enum wmi_tlv_event_id`, calls the matching handler, and frees the skb except for `WMI_MGMT_RX_EVENTID`, where `ath12k_mgmt_rx_event()` takes skb ownership.
  - The dispatcher also routes UTF events to testmode segmented or unsegmented handlers based on `ATH12K_FLAG_FTM_SEGMENTED`, ignores some unsupported/frequent events, and logs unknown event IDs.
- WMI/HTC setup:
  - `ath12k_connect_pdev_htc_service()` connects one WMI control HTC service endpoint, installs WMI HTC endpoint callbacks, and records endpoint id plus max message length in `ab->wmi_ab`.
  - `ath12k_wmi_connect()` loops over `ab->htc.wmi_ep_count` and calls the pdev HTC connector.
  - `ath12k_wmi_pdev_attach()`, `ath12k_wmi_attach()`, `ath12k_wmi_detach()`, and the local `ath12k_wmi_pdev_detach()` initialize or tear down minimal WMI pdev/base state and completions.
- Command builders exported from this chunk include:
  - `ath12k_wmi_simulate_radar()` via private `ath12k_wmi_send_unit_test_cmd()`.
  - `ath12k_wmi_send_tpc_stats_request()`.
  - `ath12k_wmi_hw_data_filter_cmd()`.
  - WoW commands: `ath12k_wmi_wow_host_wakeup_ind()`, `ath12k_wmi_wow_enable()`, `ath12k_wmi_wow_add_wakeup_event()`, `ath12k_wmi_wow_add_pattern()`, `ath12k_wmi_wow_del_pattern()`, and `ath12k_wmi_wow_config_pno()`.
  - Offload/keepalive commands: `ath12k_wmi_arp_ns_offload()`, `ath12k_wmi_gtk_rekey_offload()`, `ath12k_wmi_gtk_rekey_getinfo()`, and `ath12k_wmi_sta_keepalive()`.
  - MLO/regulatory commands: `ath12k_wmi_mlo_setup()`, `ath12k_wmi_mlo_ready()`, `ath12k_wmi_mlo_teardown()`, `ath12k_wmi_supports_6ghz_cc_ext()`, `ath12k_wmi_send_vdev_set_tpc_power()`, and `ath12k_wmi_send_mlo_link_set_active_cmd()`.

## Control Flow

Incoming WMI RX flow starts at `ath12k_wmi_op_rx()`: it reads `cmd_id` from the WMI header, pulls the header from the skb, dispatches by event id, and then frees the skb unless a handler explicitly takes ownership. Many handlers allocate a TLV pointer table with `ath12k_wmi_tlv_parse_alloc(..., GFP_ATOMIC)`, validate required tags, convert little-endian firmware fields, update driver state or complete waiters, and free the table before return.

TPC stats event processing is a multi-event state machine guarded by `ar->data_lock` and `CONFIG_ATH12K_DEBUGFS`. The first event in a sequence must have `event_count == 0` and allocates `ar->debug.tpc_stats`; later events must increment by one. Nested TLV parsing records fixed config data, allocates arrays for regulatory power, rate arrays, and CTL power table metadata, then copies subsequent array TLVs into those allocated buffers. `end_of_event` completes `ar->debug.tpc_complete`.

RSSI dbm conversion processing first validates the fixed-param TLV at the start of the skb and extracts a pdev id. If the pdev is active, a second TLV iteration parses sub-TLVs. Noise-floor bytes are unpacked from signed little-endian 32-bit values into a 2D chain/subband array, the minimum active-chain/subband NF is selected according to current bandwidth, and `ath12k_wmi_update_rssi_offsets()` recomputes `noise_floor = min_nf_dbm + temp_offset` under `ar->data_lock`.

Outgoing command flow is consistent across the chunk: calculate exact TLV buffer length, allocate skb from `ar->wmi->wmi_ab` or `&ab->wmi_ab`, fill a fixed command TLV, append any array TLVs, log a debug line, and call `ath12k_wmi_cmd_send()`. On send failure, the skb is freed locally. On success, ownership transfers to lower WMI/HTC layers.

MLO link active command construction has mode-dependent control flow. It rejects requests with neither vdev bitmap nor link entries, derives the number of link-number entries and active/inactive vdev bitmap words from `force_mode`, builds a sequence of array TLVs, optionally sets `CRTL_F_DYNC_FORCE_LINK_NUM`, appends two empty IEEE link-id bitmap TLVs, fills disallowed-mode bitmap entries, and sends through WMI pdev 0.

## State And Data Effects

- `ab->rfkill_radio_on` is updated under `ab->base_lock`; `ab->rfkill_work` is queued after the lock is released.
- `ab->wow.wakeup_completed` is completed after successful WoW wakeup-host TLV parsing.
- `arvif->rekey_data.replay_ctr` is updated from GTK status events, and mac80211 is notified with a big-endian replay counter.
- `ar->mlo_setup_status` and `ar->mlo_setup_done` synchronize MLO setup command completion.
- `ar->debug.tpc_stats`, `ar->debug.tpc_request`, and `ar->debug.tpc_complete` coordinate debugfs TPC statistics collection. `ath12k_wmi_free_tpc_stats_mem()` frees nested arrays and resets `ar->debug.tpc_stats`.
- `ar->rssi_info.temp_offset`, `min_nf_dbm`, and `noise_floor` are updated under `ar->data_lock`.
- WMI attach/connect code mutates `ab->wmi_ab.ab`, `preferred_hw_mode`, completions, per-pdev WMI backpointers, endpoint ids, and max message lengths.
- Command builders do not usually mutate local driver state directly. They serialize state supplied by callers into firmware commands, including vdev ids, pdev ids, WoW patterns, PNO SSIDs/channels, ARP/NS tuples, GTK keys, keepalive ARP parameters, MLO partner links, TPC channel powers, and active-link policy bitmaps.

## Dependencies

- TLV parsing and building helpers: `ath12k_wmi_tlv_parse_alloc()`, `ath12k_wmi_tlv_iter()`, `ath12k_wmi_tlv_cmd_hdr()`, `ath12k_wmi_tlv_hdr()`, `ath12k_wmi_alloc_skb()`, and `ath12k_wmi_cmd_send()`.
- Object lookup and MAC integration: `ath12k_mac_get_ar_by_vdev_id()`, `ath12k_mac_get_arvif_by_vdev_id()`, `ath12k_mac_get_ar_by_pdev_id()`, `ath12k_mac_get_target_pdev_id()`, `ath12k_pdev_get_noise_floor()`, and `ath12k_p2p_noa_update_by_vdev_id()`.
- Kernel synchronization and memory primitives: RCU read-side sections, `spin_lock_bh()`, completions, workqueues, `kzalloc()`, `kzalloc_obj()`, `kfree()`, `dev_kfree_skb()`, `skb_pull()`, and `test_bit()`.
- Wireless stack callbacks and data helpers: `ieee80211_gtk_rekey_notify()`, `ether_addr_copy()`, `is_zero_ether_addr()`, `BIT()`, endian helpers, and debug/trace helpers.
- HTC dependencies: `ath12k_htc_connect_service()`, WMI control service ids, and endpoint callback functions `ath12k_wmi_htc_tx_complete()`, `ath12k_wmi_op_ep_tx_credits()`, and `ath12k_wmi_op_rx()`.
- Many WMI structs, tags, command ids, event ids, enum values, constants, and bit masks are declared outside this chunk, likely in local ath12k WMI headers and neighboring source sections.

## Risks And Invariants

- skb ownership is a central invariant in `ath12k_wmi_op_rx()`: every normal path frees the skb at `out`, while `WMI_MGMT_RX_EVENTID` must return immediately because its handler owns the skb. Adding handlers with special ownership would need the same explicit treatment.
- The chunk assumes firmware TLV lengths and caller-provided counts are sane in several command builders. For example, WoW bitmap pattern copies use `pattern_len` directly into fixed arrays, PNO uses `pno->a_networks[0]` for channel metadata, ARP/NS offload indexes caller arrays by IPv4/IPv6 counts, and MLO/TPC builders multiply counts into buffer lengths without local upper-bound checks visible here.
- `ath12k_wmi_connect()` ignores the return value from each `ath12k_connect_pdev_htc_service()` call and returns 0 if `wmi_ep_count` is not too large, so partial HTC service connect failure is not propagated in this visible code.
- `ath12k_wmi_event_mlo_setup_complete()` compares `pdev_id > ab->num_radios`; if pdev ids are zero-based and `num_radios` is a count, `pdev_id == ab->num_radios` still enters the lookup loop and simply fails later. This is probably harmless but is a boundary convention to verify with adjacent MLO code.
- TPC stats allocation is event-sequence-sensitive. Out-of-order events, duplicate event 0, missing metadata TLVs before array TLVs, or timeouts cause warnings and may free accumulated state. All TPC state mutation expects `ar->data_lock` to be held.
- TPC array size validation multiplies firmware-provided dimensions into `u32 total_size`; overflow before comparison is possible unless dimensions are bounded by firmware contract elsewhere.
- RSSI parsing falls back to one 20 MHz segment for unknown bandwidth, preserving an update rather than rejecting the event. That choice affects noise-floor state if firmware reports a new/invalid bandwidth enum.
- Several commands use pdev id conventions that differ by path: TPC event lookup adds 1 to firmware pdev id, while TPC request sends `ath12k_mac_get_target_pdev_id(ar)` and MLO commands use `ar->pdev->pdev_id`. Cross-path pdev-id mapping must remain consistent.
- `ath12k_wmi_send_mlo_link_set_active_cmd()` validates only `num_disallow_mode_comb` against its local array size. Bounds for `num_link_entry`, `num_vdev_bitmap`, and `num_inactive_vdev_bitmap` are not visible in this chunk.
- Many command functions return raw `ath12k_wmi_cmd_send()` errors and free the skb on failure. Callers must not reuse the skb or assume state changed if a send fails.

## Unresolved Cross-Chunk References

- The beginning of `ath12k_probe_resp_tx_status_event()` is above line 8861; only its parse failure, tag fetch, status warning, and cleanup tail are visible here.
- Most event handlers called by `ath12k_wmi_op_rx()` are defined outside this range, including service ready, regulatory, peer/vdev, scan, management, channel info, stats, DFS radar, delete response, 11d, OBSS color collision, and testmode event handlers.
- WMI struct definitions, tag values, event ids, command ids, bit fields, and argument struct bounds are not visible here, so the exact firmware ABI sizes and array capacities must be verified in headers.
- Callers of exported command APIs are outside this chunk. In particular, it is not visible whether they validate pattern lengths, PNO network counts, ARP/NS tuple counts, MLO entry counts, TPC power levels, or WoW wakeup event enum ranges before entering these builders.
- Initialization of `ab->wow.wakeup_completed`, `ab->rfkill_work`, `ar->mlo_setup_done`, `ar->debug.tpc_complete`, and `ar->debug.tpc_request` is outside the range.
- `ath12k_wmi_free_dbring_caps()` and any WMI db-ring capability allocation/freeing logic are outside this chunk.
- The file continues after line 11314, so later WMI command builders or helpers may share conventions or additional validation not visible in this requested slice.

