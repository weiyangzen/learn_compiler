# Research: sources/linux/drivers/net/wireless/ath/ath11k/wmi.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5186da9cbd7e_0001: lines 1-9186
- chunk_1d6f776ada5a_0002: lines 9187-10143

## Synthesized Findings

### chunk_5186da9cbd7e_0001 lines 1-9186

# Chunk Research: chunk_5186da9cbd7e_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath11k/wmi.c`
Line range: 1-9186

## Scope

This chunk covers the opening and main body of the ath11k WMI transport implementation. It includes TLV parsing helpers, WMI command allocation/sending helpers, most command builders used by mac80211/ath11k subsystems, service-ready capability parsing, regulatory event parsing, scan/event/stat handling, HTC service connection for WMI receive/transmit callbacks, radar simulation support, and the beginning of firmware debug-log configuration.

The chunk starts with includes and local TLV parse state structures. It ends at line 9186 inside `ath11k_wmi_fw_dbglog_cfg()`, immediately after emitting the debug-log bitmap array TLV header. The switch over `dbglog->param`, the command send, and the function close are visible just beyond this chunk and are therefore treated as a cross-chunk continuation.

## APIs And Entry Points

The visible public/non-static functions form the host-to-firmware WMI command surface for this part of ath11k:

- Generic WMI transport helpers: `ath11k_wmi_tlv_parse_alloc()`, `ath11k_wmi_alloc_skb()`, `ath11k_wmi_cmd_send()`.
- VDEV lifecycle and configuration: `ath11k_wmi_vdev_create()`, `ath11k_wmi_vdev_delete()`, `ath11k_wmi_vdev_stop()`, `ath11k_wmi_vdev_down()`, `ath11k_wmi_vdev_start()`, `ath11k_wmi_vdev_up()`, `ath11k_wmi_vdev_set_param_cmd()`, `ath11k_wmi_vdev_install_key()`, spectral configure/enable helpers, TPC power, FILS/probe/beacon template helpers, and BSS color/OBSS commands.
- Peer commands: peer create/delete/set-param, peer flush TIDs, RX reorder setup/remove, peer association complete, ADDBA/DELBA helpers, peer pktlog filter, and CFR capture configuration.
- PDEV/SOC commands: set regdomain, set pdev param, power-save mode, suspend/resume, BSS channel info request, force firmware hang, stats request, temperature request, DFS phyerr offload enable, pktlog enable/disable, init/current country, thermal mitigation, 11d scan start/stop, LRO configuration, hardware mode setting, WMI init command construction, and DMA ring configuration.
- TWT commands: default TWT parameter fill, enable/disable, add/delete/pause/resume dialog.
- Wait and init synchronization: `ath11k_wmi_wait_for_service_ready()`, `ath11k_wmi_wait_for_unified_ready()`, `ath11k_wmi_cmd_init()`.
- Debug/test commands: `ath11k_wmi_simulate_radar()` and the first part of `ath11k_wmi_fw_dbglog_cfg()`.

Static entry points in this chunk are equally important because they are registered as HTC callbacks or dispatched from WMI events:

- `ath11k_wmi_tlv_op_rx()` is the central WMI event dispatcher for received HTC frames.
- `ath11k_wmi_htc_tx_complete()` and `ath11k_wmi_op_ep_tx_credits()` wake WMI send waiters.
- `ath11k_connect_pdev_htc_service()` connects each WMI HTC service endpoint and installs those callbacks.
- Event handlers cover service-ready, ready, regulatory channel list, peer/vdev completions, beacon status, management RX/TX completion, scan state, roam, channel survey, key install completion, service availability, stats, CSA, DFS radar, temperature, FILS, probe response status, WOW wakeup, 11d country change, peer power-save state, GTK offload status, P2P NoA, and CFR capture.

## Core TLV And Send Flow

The low-level parse path is:

1. `ath11k_wmi_tlv_iter()` walks a byte buffer as WMI TLVs, checking each TLV header is present, the TLV payload length fits inside the remaining buffer, and any known tag satisfies the minimum length in `wmi_tlv_policies`.
2. A caller-provided iterator consumes each tag. `ath11k_wmi_tlv_parse()` uses `ath11k_wmi_tlv_iter_parse()` to build a tag-indexed table, while complex events use custom iterators to preserve repeated-array ordering.
3. `ath11k_wmi_tlv_parse_alloc()` allocates a `WMI_TAG_MAX` table, parses `skb->data`, and returns either the table or an error pointer.

The command send path is:

1. Command helpers compute a payload size, usually including fixed command structs plus one or more array TLVs rounded to 32-bit alignment.
2. `ath11k_wmi_alloc_skb()` allocates via `ath11k_htc_alloc_skb()`, reserves `WMI_SKB_HEADROOM`, zeroes the rounded length, and warns if the data pointer is not 4-byte aligned.
3. Command helpers populate `tlv_header` fields using `FIELD_PREP(WMI_TLV_TAG, ...)` and `FIELD_PREP(WMI_TLV_LEN, ...)`, fill firmware command fields, and append nested TLVs where needed.
4. `ath11k_wmi_cmd_send()` pushes a `wmi_cmd_hdr` through `ath11k_wmi_cmd_send_nowait()` and waits on either WMI credit flow (`wmi_ab->tx_credits_wq`, retrying `-EAGAIN`) or CE descriptor availability (`wmi->tx_ce_desc_wq`, retrying `-ENOBUFS`), with crash-flush remapping to `-ESHUTDOWN`.
5. On send failure, most helpers warn and free the skb. On success, skb ownership transfers to HTC.

## Command Construction Coverage

VDEV commands encode interface lifecycle and per-interface data. Creation sends vdev type/subtype, PDEV ID, MBSSID flags, MAC address, and supported TX/RX streams for 2 GHz and 5 GHz. Start/restart builds a `wmi_channel`, handles HE/VHT/HT/channel/DFS flags, hidden SSID, PMF, LDPC, and hardware crypto disabled flags. `ath11k_wmi_vdev_up()` merges explicit nontransmitted BSSID parameters with `ieee80211_bss_conf` data for station MBSSID cases.

Peer commands map ath11k/mac80211 peer state into WMI peer records. `ath11k_wmi_copy_peer_flags()` derives WMI peer flags for QoS, APSD, HT/VHT/HE, bandwidth, STBC, LDPC, TWT requester/responder, authorization and handshake requirements, safe mode, and PMF. `ath11k_wmi_send_peer_assoc_cmd()` emits legacy rates, HT rates, VHT MCS, and a variable count of HE MCS rate sets.

Scan commands initialize default dwell/rest/probe values in `ath11k_wmi_start_scan_init()`, then `ath11k_wmi_send_scan_start_cmd()` emits arrays for channel list, SSID list, BSSID list, extra IEs, short-SSID hints, and BSSID hints. `ath11k_wmi_send_scan_chan_list_cmd()` chunks the regulatory channel list based on `wmi_ab->max_msg_len[ar->pdev_idx]`, appending to firmware state after the first send.

Template and offload commands in this range include management TX with optional CFR capture TX params, beacon templates with CSA/MBSSID/EMA metadata, P2P GO beacon IE, FILS discovery templates, probe response templates, beacon offload control, FILS discovery enable, GTK-related event handling, and P2P NoA event handling.

Regulatory and country commands include setting initial/current country, setting pdev regdomain, handling 11d country scan start/stop, and parsing legacy and extended regulatory channel-list events. Extended regulatory parsing covers 2 GHz, 5 GHz, AP 6 GHz rules, and client 6 GHz rules for LPI, standard-power, and very-low-power AP types.

TWT and HE spatial reuse commands include TWT enable/disable and dialog operations, OBSS PD spatial reuse, SRG and non-SRG BSS-color/partial-BSSID enable bitmaps, OBSS color collision detection config, and BSS color change enable.

Diagnostics and debug-style commands include pktlog enable/disable/filtering, firmware hang trigger, unit-test command emission for radar simulation, DMA ring config for direct-buffer modules, LRO seed/config generation, spectral scan config/enable, peer CFR capture config, and the visible beginning of firmware debug-log config.

## Event Dispatch And Control Flow

`ath11k_wmi_tlv_op_rx()` owns received WMI skb dispatch. It reads the WMI command/event ID from the command header, traces it, pulls the header, and switches on the WMI event ID. All non-management-RX events fall through to a common `dev_kfree_skb(skb)` path after handling. `ath11k_mgmt_rx_event()` is special: it takes ownership of the skb, either frees it on error/drop or passes it into `ieee80211_rx_ni()`.

Service-ready flow:

- `WMI_SERVICE_READY_EVENTID` copies target capability fields and service bitmap into `ab->target_caps` and `ab->wmi_ab.svc_map`.
- `WMI_SERVICE_READY_EXT_EVENTID` parses hardware mode capabilities, MAC/PHY capabilities, HAL regulatory capabilities, and optionally DMA ring capabilities. It selects `ab->wmi_ab.preferred_hw_mode`, fills `ab->pdevs[]`, `ab->hal_reg_cap[]`, `ab->target_pdev_ids[]`, `ab->num_radios`, and allocates `ab->reg_info_store` if needed.
- If firmware advertises `WMI_TLV_SERVICE_EXT2_MSG`, service-ready completion is delayed until `WMI_SERVICE_READY_EXT2_EVENTID`; otherwise EXT completes `ab->wmi_ab.service_ready`.
- `WMI_READY_EVENTID` copies base MAC/pktlog checksum and optional per-PDEV MAC addresses, then completes `ab->wmi_ab.unified_ready`.

Operational event flow:

- VDEV/peer/key association completions resolve `vdev_setup_done`, `vdev_delete_done`, `peer_delete_done`, `peer_assoc_done`, or `install_key_done`, usually after resolving a vdev ID to `struct ath11k *` under RCU.
- Scan events update `ar->scan.state`, complete `ar->scan.started` or `ar->scan.on_channel`, clear/update `ar->scan_channel`, and call `__ath11k_mac_scan_finish()` on completion/dequeue/start failure.
- Management TX completion removes an skb from `ar->txmgmt_idr`, unmaps DMA, sets mac80211 TX status/ACK signal, calls `ieee80211_tx_status_irqsafe()`, decrements `ar->num_pending_mgmt_tx`, and wakes `txmgmt_empty_waitq` when empty.
- Management RX parses WMI RX metadata, reshapes the skb to the frame payload, byte-swaps through CE helper, computes mac80211 RX status, filters CAC/decrypt/key/cache/CRC errors, handles protected management flags, notifies beacon handling, and injects to mac80211.
- Regulatory events allocate `cur_regulatory_info`, parse rules, call `ath11k_reg_handle_chan_list()`, then free/reset rule storage on failure.
- Stats events build temporary `ath11k_fw_stats` lists from WMI pdev/vdev/beacon/RSSI payloads, splice them into `ar->fw_stats` or hand them to debugfs processing, and complete `fw_stats_done`/`fw_stats_complete`.
- DFS radar, CSA switch count, OBSS color collision, GTK rekey, P2P NoA, CFR capture, thermal, FILS, probe-response TX status, WOW wakeup, and 11d new-country events bridge firmware notifications into mac80211/cfg80211 or ath11k subsystem callbacks.

## State And Data Effects

Global/base state updated in this chunk includes:

- `ab->wmi_ab.svc_map`, `service_ready`, `unified_ready`, WMI endpoint IDs, per-endpoint max message length, preferred hardware mode, WLAN resource config, memory chunks, WMI tx waitqueues, and service-ready completions.
- `ab->target_caps`, `ab->target_pdev_ids[]`, `ab->target_pdev_count`, `ab->pdevs[]`, `ab->num_radios`, `ab->hal_reg_cap[]`, `ab->reg_info_store`, `ab->db_caps`, `ab->num_db_cap`, `ab->mac_addr`, `ab->pktlog_defs_checksum`, `ab->pdevs_macaddr_valid`, `ab->new_alpha2`, and `ab->wow.wakeup_completed`.
- `ab->workqueue` is used for beacon TX work and 11d country update work.

Per-radio/per-vif/per-station state updated in this chunk includes:

- `ar->twt_enabled`, scan state fields, `scan_channel`, `last_wmi_vdev_start_status`, `max_allowed_tx_power`, `install_key_status`, survey data, firmware stats lists/completions, `state_11d`, `completed_11d_scan`, TX-management IDR/pending counters, and `ps_timekeeper_enable` traced peer power-save duration data.
- `arvif->bcn_tx_work`, `arvif->rekey_data.replay_ctr`, and P2P NoA data via `ath11k_p2p_noa_update_by_vdev_id()`.
- `arsta->chain_signal[]`, `arsta->rssi_beacon`, peer power-save state/validity/start/duration timestamps.

Memory ownership is mixed:

- Command skb ownership transfers to HTC on successful `ath11k_wmi_cmd_send()`, while callers free on failed sends.
- TLV parse tables from `ath11k_wmi_tlv_parse_alloc()` must be freed with `kfree(tb)`.
- Regulatory rule arrays are allocated per event and must be released with `ath11k_reg_reset_info()` on failure or by downstream regulatory handling on success.
- Firmware stats are accumulated in temporary lists, then either spliced into persistent `ar->fw_stats` lists or freed via `ath11k_fw_stats_free()`.
- `ath11k_mgmt_rx_event()` consumes its skb rather than allowing dispatcher cleanup.

Synchronization visible in this range includes RCU for active pdev/vdev/peer lookups, `ab->base_lock` for peer and country state, `ar->data_lock` for scan/stats/survey and peer power-save state, `ar->txmgmt_idr_lock` for management TX IDR access, completions for command/event rendezvous, waitqueues for WMI flow control and TX management draining, and workqueue dispatch for deferred operations.

## Dependencies

This chunk depends on Linux kernel networking and driver infrastructure:

- Kernel APIs: skbuff, completion, wait queues, IDR, spinlocks, RCU, workqueues, DMA mapping, random bytes, endian helpers, `FIELD_PREP`/`FIELD_GET`, list APIs, `scnprintf`, `WARN_ON_ONCE`, and allocation helpers.
- mac80211/cfg80211 APIs: `ieee80211_rx_ni()`, `ieee80211_tx_status_irqsafe()`, `ieee80211_ready_on_channel()`, `ieee80211_report_low_ack()`, `ieee80211_obss_color_collision_notify()`, `ieee80211_csa_finish()`, `ieee80211_radar_detected()`, `ieee80211_gtk_rekey_notify()`, channel/frequency helpers, RX/TX status structs, and STA lookup.
- ath11k local headers and modules: `core.h`, `debug.h`, `mac.h`, `hw.h`, `peer.h`, `testmode.h`, `p2p.h`, plus WMI structs/constants that are declared outside this `.c` file.
- ath11k subsystem callbacks: HTC send/connect (`ath11k_htc_send()`, `ath11k_htc_alloc_skb()`, `ath11k_htc_connect_service()`), CE byte swapping, mac lookup and scan/beacon helpers, regulatory conversion/handling/reset helpers, debugfs firmware stats processing, thermal event delivery, direct-buffer release, testmode WMI event delivery, P2P NoA update, CFR capture processing, and tracepoints.
- Hardware parameter hooks in `ab->hw_params`, especially `credit_flow`, `support_off_channel_tx`, `single_pdev_only`, `max_radios`, and `hw_ops->wmi_init_config()`.

## Risks And Invariants

TLV correctness is the core invariant. Every command payload must have exact firmware ABI struct layout, TLV tag, TLV length, alignment, and nested-array ordering. Many helpers perform manual pointer arithmetic; incorrect lengths can corrupt later TLVs or cause firmware to reject commands.

The parser validates top-level TLV length and minimum known-tag sizes, but repeated arrays are often validated by custom iterators that rely on expected tag order. Service-ready EXT parsing in particular treats successive `WMI_TAG_ARRAY_STRUCT` payloads positionally: hardware mode caps, MAC/PHY caps, ext HAL reg caps, chainmask combo, chainmask cap, OEM DMA caps, then DMA ring caps. Firmware ordering changes would break interpretation.

Most event parsers use `GFP_ATOMIC` and run from HTC receive context. Blocking operations must be avoided there; workqueue/completion handoff is used where needed.

Resource cleanup is error-sensitive. For example, `ath11k_service_ready_ext_event()` frees direct-buffer caps on parse error, but the visible error path does not free `svc_rdy_ext.mac_phy_caps` if it was allocated before a later parse failure. Regulatory extended parsing performs many allocations and relies on `ath11k_reg_reset_info()` through the caller for cleanup on failures.

SKB ownership differs by event. `ath11k_wmi_tlv_op_rx()` normally frees the skb after dispatch, but `WMI_MGMT_RX_EVENTID` returns immediately because `ath11k_mgmt_rx_event()` owns the skb. Any new event added to this switch must match the correct ownership pattern.

Locking order matters: peer lookups often take RCU then `ab->base_lock`; scan/stats/survey updates take `ar->data_lock`; management TX completion takes `ar->txmgmt_idr_lock` before reporting to mac80211. Calling paths that already hold these locks must avoid re-entering WMI handlers in incompatible contexts.

Several array/count fields trust caller-provided parameter structs. Scan start, peer association, TPC power, channel list, thermal levels, and debug/test commands derive allocation sizes from counts and then write loops. Their safety depends on upstream bounds matching the fixed arrays in the parameter structs and firmware ABI limits.

The visible `ath11k_wmi_send_scan_start_cmd()` BSSID-hint copy appears direction-sensitive: the call copies from `hint_bssid->bssid.addr` into `params->hint_bssid[i].bssid.addr`, even though the command buffer is being populated. That is a local risk to verify against adjacent history or later fixes before changing behavior.

`ath11k_pull_reg_chan_list_update_ev()` logs `reg_info->status_code` before assigning it from firmware status, so the debug line may report stale zero-initialized status rather than event status. The same pattern appears in the extended regulatory parser.

Hardware-mode selection indexes `ath11k_hw_mode_pri_map[mode]` and `[pref]` using firmware-provided or stored enum values. Correctness depends on those values being within the map bounds and `preferred_hw_mode` initially being `WMI_HOST_HW_MODE_MAX`.

Management RX status handling assumes valid WMI channel/frequency metadata. Invalid channels trigger `WARN_ON_ONCE(1)` and drop the skb. Protected-frame flag rewriting intentionally preserves robust/PMF behavior; accidental changes could affect security semantics.

Command send retry only waits while the immediate send error is `-EAGAIN` or `-ENOBUFS`. Other transport errors return directly. Callers generally free the skb after a nonzero return, so `ath11k_wmi_cmd_send_nowait()` must leave the skb in a valid caller-owned state on failure; it currently pulls the pushed command header on `ath11k_htc_send()` failure.

## Unresolved Cross-Chunk References

- `ath11k_wmi_fw_dbglog_cfg()` starts at line 9166 and continues past line 9186. The remainder sends `WMI_DBGLOG_CFG_CMDID`, clears bitmap state for module bitmap parameters, handles invalid debug-log params, and returns/logs the result outside this chunk.
- Lines after 9186 also contain the public WMI attach/connect/detach functions, WOW host wakeup/configuration helpers, PNO generation/configuration, ARP/NS offload, GTK rekey offload command builders, BIOS SAR/GEO table commands, station keepalive, and `ath11k_wmi_supports_6ghz_cc_ext()`.
- WMI struct definitions, command IDs, tags, service bits, and constants are declared outside this file, primarily in ath11k WMI headers. This chunk cannot validate their numeric ABI values.
- `ath11k_reg_handle_chan_list()` ownership of successfully parsed regulatory rule arrays is outside this chunk. The visible caller frees only the `cur_regulatory_info` wrapper on success.
- `ath11k_mac_*`, `ath11k_peer_*`, `ath11k_debugfs_*`, `ath11k_dbring_*`, `ath11k_process_cfr_capture_event()`, `ath11k_tm_wmi_event()`, and `ath11k_thermal_event_temperature()` implement downstream behavior but are not defined here.
- The paired receive/transmit setup after `ath11k_connect_pdev_htc_service()` is incomplete in this chunk because `ath11k_wmi_connect()`, `ath11k_wmi_pdev_attach()`, `ath11k_wmi_attach()`, and detach helpers are all below the requested line range.
- Firmware event sequencing assumptions, especially service-ready EXT/EXT2 ordering and repeated-array order inside service-ready EXT, are visible here but can only be confirmed against firmware interface documentation or WMI header comments outside this chunk.


### chunk_1d6f776ada5a_0002 lines 9187-10143

# Chunk Research: chunk_1d6f776ada5a_0002

Source: `sources/linux/drivers/net/wireless/ath/ath11k/wmi.c`  
Line range: 9187-10143

## Scope

This chunk covers the tail of a dbglog configuration sender followed by WMI attach/connect setup, Wake-on-WLAN command encoders, PNO/NLO offload command generation, ARP/NS and GTK rekey offload encoders, BIOS SAR/GEO table commands, station keepalive command generation, and a 6 GHz country-code-extension support predicate.

## APIs And Entry Points

- `ath11k_wmi_connect(struct ath11k_base *ab)` connects each advertised HTC WMI endpoint by calling `ath11k_connect_pdev_htc_service(ab, i)`. It rejects an endpoint count larger than `ab->hw_params.max_radios`.
- `ath11k_wmi_pdev_attach(struct ath11k_base *ab, u8 pdev_id)` initializes `ab->wmi_ab.wmi[pdev_id].wmi_ab` and refreshes `ab->wmi_ab.ab`.
- `ath11k_wmi_attach(struct ath11k_base *ab)` attaches pdev 0, initializes `ab->wmi_ab.preferred_hw_mode`, and initializes `service_ready` and `unified_ready` completions.
- `ath11k_wmi_detach(struct ath11k_base *ab)` iterates WMI endpoints through the local `ath11k_wmi_pdev_detach()` helper and frees direct-buffer-ring capabilities with `ath11k_wmi_free_dbring_caps(ab)`.
- `ath11k_wmi_hw_data_filter_cmd()` sends `WMI_HW_DATA_FILTER_CMDID` for a vdev. When disabling it sends an all-ones hardware filter bitmap.
- WoW entry points include `ath11k_wmi_wow_host_wakeup_ind()`, `ath11k_wmi_wow_enable()`, `ath11k_wmi_wow_add_wakeup_event()`, `ath11k_wmi_wow_add_pattern()`, `ath11k_wmi_wow_del_pattern()`, and `ath11k_wmi_wow_config_pno()`.
- Static PNO helpers `ath11k_wmi_op_gen_config_pno_start()` and `ath11k_wmi_op_gen_config_pno_stop()` return prepared skbs or `ERR_PTR(-ENOMEM)`.
- Static offload helpers `ath11k_wmi_fill_ns_offload()` and `ath11k_wmi_fill_arp_offload()` append TLV arrays into an skb buffer and advance the caller-owned pointer.
- `ath11k_wmi_arp_ns_offload()` serializes `arvif->arp_ns_offload` into `WMI_SET_ARP_NS_OFFLOAD_CMDID`.
- `ath11k_wmi_gtk_rekey_offload()` sends enable/disable GTK offload material from `arvif->rekey_data`; `ath11k_wmi_gtk_rekey_getinfo()` requests GTK offload status.
- `ath11k_wmi_pdev_set_bios_sar_table_param()` and `ath11k_wmi_pdev_set_bios_geo_table_param()` send BIOS SAR/GEO pdev tables.
- `ath11k_wmi_sta_keepalive()` sends `WMI_STA_KEEPALIVE_CMDID`, optionally including ARP response parameters.
- `ath11k_wmi_supports_6ghz_cc_ext()` returns whether firmware advertises `WMI_TLV_SERVICE_REG_CC_EXT_EVENT_SUPPORT` and the radio state says `ar->supports_6ghz`.

The exported functions are declared in `wmi.h` and are called from `core.c`, `wow.c`, and `mac.c`. The PNO and ARP/NS filler helpers are private to this chunk.

## Control Flow

Most functions follow the same command-sender pattern: compute a fixed or composite TLV length, allocate an skb with `ath11k_wmi_alloc_skb()`, fill `skb->data` with a packed WMI command and trailing TLVs, call `ath11k_wmi_cmd_send()`, free the skb on send failure, and return the send status.

Initialization flow is separate. `ath11k_wmi_attach()` attaches pdev 0 first, sets a default `preferred_hw_mode` of `WMI_HOST_HW_MODE_MAX`, conditionally forces `WMI_HOST_HW_MODE_SINGLE` for single-pdev multi-RXDMA hardware, and prepares two completions that later service-ready handling relies on. `ath11k_wmi_connect()` then connects one HTC service per WMI endpoint.

WoW configuration is split into small commands. Wake events use `event_bitmap = 1 << event`; bitmap wake patterns build a `WMI_TAG_WOW_ADD_PATTERN_CMD` followed by one bitmap pattern array and several empty pattern-type arrays; deletion sends only vdev, pattern id, and `WOW_BITMAP_PATTERN`.

PNO start generation constructs `WMI_TAG_NLO_CONFIG_CMD` with start flags, dwell/period/cycle parameters, optional passive-scan and MAC randomization flags, an array of `nlo_configured_parameters`, and one channel list. PNO stop is a minimal command with `WMI_NLO_CONFIG_STOP`. The public `ath11k_wmi_wow_config_pno()` chooses start versus stop from `pno_scan->enable` and sends both via `WMI_NETWORK_LIST_OFFLOAD_CONFIG_CMDID`.

ARP/NS offload assembly writes base NS tuples, ARP tuples, and optional extended NS tuples when `offload->ipv6_count > WMI_MAX_NS_OFFLOADS`. The NS helper has two modes: base mode always reserves `WMI_MAX_NS_OFFLOADS` tuples and starts at index 0; extended mode reserves only the extra tuple count and starts at index `WMI_MAX_NS_OFFLOADS`.

GTK rekey offload has three opcodes encoded in the same command structure: enable copies KCK/KEK/replay counter material, disable sends only a disable flag, and getinfo sends a request-status flag. The getinfo path is expected to pair with the GTK status event parser in an earlier chunk.

## State And Data Ownership

- `ab->wmi_ab` is the central WMI state touched here. Attach sets back-pointers, preferred hardware mode, and completions; detach releases db-ring capability allocations.
- `ab->htc.wmi_ep_count` decides how many pdev WMI handles are connected or detached.
- `ar->wmi`, `ar->ab`, and `ar->pdev->pdev_id` provide command routing and pdev identity for most WMI commands.
- `arvif->vdev_id` identifies the firmware vdev for WoW, ARP/NS, GTK, and keepalive commands.
- `arvif->arp_ns_offload` is populated outside this chunk by mac-layer IPv4/IPv6 address tracking and consumed here when WoW ARP/NS offload is enabled or disabled.
- `arvif->rekey_data` is populated by the mac80211 GTK rekey callback and consumed here for GTK offload.
- `pno_scan` carries converted cfg80211 scheduled-scan/PNO state from `wow.c`; this chunk serializes it without validating all array bounds.
- SKB ownership transfers to `ath11k_wmi_cmd_send()` on success. On failure each sender frees the skb locally.

## Dependencies

This chunk depends on WMI constants, packed command structures, and public prototypes in `wmi.h`, including TLV tags, command IDs, WoW event/pattern enums, PNO structures, ARP/NS tuple structures, GTK opcodes, BIOS SAR constants, and keepalive method values. It depends on `core.h` for `struct ath11k_base`, `struct ath11k`, `struct ath11k_vif`, `struct ath11k_arp_ns_offload`, and `struct ath11k_rekey_data`.

Runtime dependencies include:

- `ath11k_wmi_alloc_skb()` and `ath11k_wmi_cmd_send()` from earlier in `wmi.c`.
- `ath11k_ce_byte_swap()` for CE-endian formatting of variable byte buffers and key/address material.
- `ath11k_connect_pdev_htc_service()` for WMI endpoint connection.
- `ath11k_wmi_free_dbring_caps()` for detach cleanup.
- Kernel helpers/macros such as `FIELD_PREP`, `BIT`, `roundup`, `test_bit`, `ether_addr_copy`, `cpu_to_le64`, `IS_ERR_OR_NULL`, and skb allocation/free APIs.
- Callers in `wow.c` hold higher-level WoW sequencing, event selection, wakeup completion waits, and NLO cleanup; callers in `mac.c` provide SAR table contents, keepalive arguments, IPv6 NS data, and GTK key material.

## Risks And Edge Cases

- Lines 9187-9220 are only the tail of a preceding dbglog function. The function name, allocation, and input validation are outside this chunk, so full dbglog semantics cannot be established here.
- `ath11k_wmi_connect()` returns `-1` instead of a conventional negative errno when endpoint count exceeds `max_radios`.
- `ath11k_wmi_pdev_attach()` validates against `ab->hw_params.max_radios`, while `ath11k_wmi_pdev_detach()` validates against `MAX_RADIOS`; the two bounds are related but not identical in this chunk.
- `ath11k_wmi_wow_add_wakeup_event()` uses `(1 << event)`. Callers in `wow.c` iterate events below `WOW_EVENT_MAX`, but this function itself does not guard against an out-of-range enum value or a shift wider than `int`.
- `ath11k_wmi_wow_add_pattern()` copies `pattern_len` bytes into fixed 148-byte buffers and byte-swaps `roundup(pattern_len, 4)` bytes. The direct caller checks the max pattern size, but this function has no local length validation.
- PNO start generation sizes the channel-list TLV from `pno->a_networks[0].channel_count` and the SSID array from `pno->uc_networks_count`. It assumes prior conversion bounded both fields and assumes at least network index 0 is meaningful.
- In `ath11k_wmi_fill_ns_offload()`, extended mode computes `offload->ipv6_count - WMI_MAX_NS_OFFLOADS`; callers only use extended mode after checking that count is larger, but the helper itself does not defend against underflow if reused incorrectly.
- ARP/NS offload serializes addresses when `enable` is true but still emits tuple headers and reserved tuple slots when disabled. Firmware is expected to interpret absent valid flags as disabled tuples.
- GTK offload copies KCK with `sizeof(cmd->kck)` but byte-swaps it using `GTK_OFFLOAD_KEK_BYTES`. These constants are both 16 in the visible header, but the naming mismatch is fragile if sizes diverge.
- BIOS SAR/GEO table commands allocate aligned trailing array lengths but only copy the actual SAR bytes; reserved bytes are left as allocated skb contents unless `ath11k_wmi_alloc_skb()` zeroes them in an earlier chunk.
- `ath11k_wmi_sta_keepalive()` always appends an ARP-response TLV even for non-ARP keepalive methods; non-ARP methods leave ARP payload fields at allocation defaults.
- `ath11k_wmi_supports_6ghz_cc_ext()` is a lightweight predicate and does not prove that subsequent regulatory event handling paths are active or complete.

## Unresolved Cross-Chunk References

- The start of the dbglog configuration function precedes this range; the local variables and callers for the code at lines 9187-9220 are unresolved in this chunk.
- `ath11k_wmi_cmd_send()`, `ath11k_wmi_alloc_skb()`, and event parser paths, including GTK status handling and WoW wakeup events, are defined in earlier portions of `wmi.c`.
- Service-ready and unified-ready completion users are outside this range; this chunk only initializes the completions.
- `ath11k_wmi_free_dbring_caps()` and the db-ring capability allocation lifecycle are outside this range.
- The conversion and validation of cfg80211 WoW/PNO patterns into `struct wmi_pno_scan_req` and pattern buffers lives in `wow.c`, outside the source file chunk.
- Population of `arvif->arp_ns_offload` and `arvif->rekey_data` is in mac-layer callbacks, not in this chunk.
- BIOS SAR table construction and service gating occur in `mac.c`; this chunk only serializes and sends the WMI commands.

