# Research: sources/linux/drivers/net/wireless/ath/ath12k/mac.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_04444451185b_0001: lines 1-9390
- chunk_f195ca853cce_0002: lines 9391-15245

## Synthesized Findings

### chunk_04444451185b_0001 lines 1-9390

# Chunk Research: chunk_04444451185b_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath12k/mac.c`
Line range: 1-9390

## Scope

This chunk covers the first 9390 lines of the ath12k mac80211 integration source. It includes static channel/rate/capability tables, many exported mac80211 operation callbacks, monitor and scan control, beacon/BSS change handling, peer association argument construction, station state handling, key install/caching, rate-control updates, WMM/U-APSD configuration, HT/VHT/HE/EHT capability construction, antenna chain-mask programming, and the management-over-WMI transmit queue through `ath12k_mac_mgmt_tx()`.

The chunk ends in the middle of the declaration for `ath12k_mac_add_p2p_noa_ie()` at lines 9389-9390; its body and following management/multicast TX helpers are outside this chunk.

## APIs And Entry Points

Visible exported/helper APIs include:

- `ath12k_mac_he_convert_tones_to_ru_tones()`: maps HE RU tone counts to internal RU constants, defaulting to `RU_26`.
- `ath12k_mac_eht_gi_to_nl80211_eht_gi()`: maps firmware SGI encodings to nl80211 EHT GI values, defaulting to 0.8 us.
- `ath12k_mac_eht_ru_tones_to_nl80211_eht_ru_alloc()`: maps EHT RU tone aggregates to nl80211 EHT RU allocation enums.
- `ath12k_mac_bw_to_mac80211_bw()` and `ath12k_mac_mac80211_bw_to_ath12k_bw()`: convert between ath12k bandwidth enums and mac80211 `rate_info_bw`.
- `ath12k_mac_hw_ratecode_to_legacy_rate()`, `ath12k_mac_bitrate_to_idx()`, and `ath12k_mac_hw_rate_to_idx()`: convert legacy rate codes, bitrates, and rate-table indexes.
- `ath12k_mac_get_link_bss_conf()`, `ath12k_mac_get_arvif()`, `ath12k_mac_get_arvif_by_vdev_id()`, `ath12k_mac_get_ar_by_vdev_id()`, `ath12k_mac_get_ar_by_pdev_id()`, `ath12k_get_ar_by_vif()`, and `ath12k_mac_get_target_pdev_id()`: resolve per-link/per-radio driver objects from mac80211, vdev, or pdev state.
- `ath12k_mac_peer_cleanup_all()` and `ath12k_mac_dp_peer_cleanup()`: clear datapath peers, rhash entries, self peers, and counters after teardown/assertion.
- `ath12k_mac_vdev_stop()`: stops a normal vdev through WMI, waits for `vdev_setup_done`, decrements started-vdev count, and clears CAC state.
- `ath12k_mac_op_config()`: mac80211 config callback stub returning success in this chunk.
- `ath12k_mac_handle_beacon()` and `ath12k_mac_handle_beacon_miss()`: process STA beacon reception/miss events and schedule connection-loss fallback.
- `ath12k_mac_op_change_vif_links()`: allocates/removes per-link VIFs for MLO link-map changes.
- `ath12k_mac_op_vif_cfg_changed()` and `ath12k_mac_op_link_info_changed()`: mac80211 BSS/vif config callbacks; update AP SSID, association/disassociation, and per-link cached BSS changes.
- `__ath12k_mac_scan_finish()`, `ath12k_mac_scan_finish()`, `ath12k_mac_op_hw_scan()`, and `ath12k_mac_op_cancel_hw_scan()`: scan completion, split-radio scan startup, cancellation, timeout, and scan-vdev cleanup.
- `ath12k_mac_get_fw_stats()` and `ath12k_mac_op_get_txpower()`: request firmware stats and report tx power to mac80211 with cached/fallback behavior.
- `ath12k_mac_op_set_key()`: installs, removes, or caches keys across single-link and MLO stations/vifs.
- `ath12k_mac_op_sta_state()`, `ath12k_mac_op_sta_set_txpwr()`, `ath12k_mac_op_link_sta_rc_update()`, `ath12k_mac_op_change_sta_links()`, and `ath12k_mac_op_can_activate_links()`: station lifecycle, per-peer tx power, rate-control updates, MLO link STA addition, and active-link admission.
- `ath12k_mac_op_conf_tx()`: WMM queue and STA U-APSD configuration callback, with cache-before-vdev-create support.
- `ath12k_mac_mgmt_tx()` and `ath12k_mac_tx_mgmt_pending_free()`: enqueue management frames for WMI transmit and free pending management TX buffers.

Important static helpers in this chunk provide phymode stringification, MPDU-density conversion, tx-BSSID/transmitted-BSS resolution, target pdev selection for single-pdev devices, txpower/rtscts/kickout configuration, monitor-vdev lifecycle, beacon template generation including EMA/MBSSID/P2P IE handling, peer-association field population, HE/EHT/VHT TX beamforming setup, BSS association/disassociation, rate mask and fixed-rate programming, MLO link selection, station add/remove/authorize/disassociate, HT/VHT/HE/EHT capability construction, and management action-frame element patching.

## Data Tables And Static Configuration

- Channel arrays define 2.4 GHz, 5 GHz, and 6 GHz channels through `CHAN2G`, `CHAN5G`, and `CHAN6G` macros. The 6 GHz list includes channel 2 plus operating-class 131-135 channels 1 through 233.
- `ath12k_legacy_rates` holds CCK and OFDM legacy rates; aliases split this into `ath12k_g_rates` and `ath12k_a_rates`.
- `ath12k_phymodes[band][width]` maps nl80211 band/channel widths to firmware `wmi_phy_mode`, favoring 11be/EHT modes and marking unsupported widths as `MODE_UNKNOWN`.
- `ath12k_mac_mon_status_filter_default` exports the default monitor-status HTT RX ring filter flags.
- `ath12k_smps_map` maps WLAN HT SMPS capability encodings to WMI peer SMPS states.

## Major Control Flow

### Object Resolution And Locking

Most helpers assume the wiphy lock, RCU read lock, or datapath/base spinlocks depending on object lifetime:

- `ath12k_mac_vif_link_chan()` reads `vif->link_conf[link_id]` and its `chanctx_conf` under RCU, returning a copied `cfg80211_chan_def`.
- `ath12k_mac_get_link_bss_conf()` and `ath12k_mac_get_link_sta()` use `wiphy_dereference()` and require the wiphy lock.
- `ath12k_get_arvif_iter()` iterates active interfaces atomically and returns only created `arvif` instances matching `(ar, vdev_id)`.
- `ath12k_mac_get_target_pdev_id()` returns the real pdev id for multi-pdev devices; for single-pdev devices it selects a firmware pdev id by active vif channel band or falls back to `fw_pdev[0]`.

### Monitor Vdev Lifecycle

Monitor mode is split into:

- `ath12k_mac_monitor_vdev_start()`: builds `wmi_vdev_start_req_arg` from a channel context, starts WMI vdev, waits for setup completion, then brings it up.
- `ath12k_mac_monitor_start()`: finds an existing channel context for the radio, starts the monitor vdev, configures monitor HTT rings, and updates `monitor_started`/`num_started_vdevs`.
- `ath12k_mac_monitor_vdev_stop()` and `ath12k_mac_monitor_stop()`: stop/down the monitor vdev, wait for setup completion, restore monitor ring filtering, and decrement `num_started_vdevs`.
- `ath12k_mac_monitor_vdev_delete()`: deletes the monitor vdev, waits for delete completion, updates allocated/free vdev maps, and resets monitor vdev state.

### Beacon And BSS Configuration

AP beacon handling uses mac80211 beacon templates and WMI template commands:

- `ath12k_mac_setup_bcn_tmpl()` exits for non-AP vdevs, resolves the transmitted MBSSID link if present, handles EMA lists through `ath12k_mac_setup_bcn_tmpl_ema()`, otherwise gets one template with mutable offsets and sends `ath12k_wmi_bcn_tmpl()`.
- `ath12k_mac_set_arvif_ies()` inspects beacon/nontransmitted MBSSID profiles for RSN/WPA IEs and beacon-protection extended capability, updating `rsnie_present`, `wpaie_present`, and `beacon_prot`.
- P2P GO beacons are special: P2P IE is sent to firmware with `ath12k_wmi_p2p_go_bcn_ie()`, then removed from the template to avoid duplication.
- `ath12k_control_beaconing()` toggles vdev up/down for AP beacon enablement and fills MBSSID tx-BSSID metadata when needed.
- `ath12k_mac_bss_info_changed()` handles beacon interval/template, DTIM, SSID/BSSID, beacon enablement, HE/EHT TXBF, ERP protection/slot/preamble, STA association changes, tx power, multicast/basic rates, TWT, OBSS PD/spatial reuse, BSS color, FILS discovery, and STA power-save updates.

### Peer Association

Peer association is constructed by `ath12k_peer_assoc_prepare()`, which clears and fills `struct ath12k_wmi_peer_assoc_arg`, then stores `arsta->peer_nss`.

Field-specific helpers include:

- Basic peer IDs, AID, listen interval, auth flag, and assoc capability.
- Crypto handshake requirements from cached AP beacon security flags or cfg80211 BSS IEs.
- Legacy, HT, VHT, HE, HE 6 GHz, and EHT rates/capabilities intersected with current bitrate masks.
- SMPS, QoS/U-APSD, phymode selection, MLO partner-link metadata, PPE thresholds, puncturing bitmap, and NSS overrides for 160/320 MHz cases.

Association flows:

- `ath12k_bss_assoc()` is used for STA association to AP. It finds the AP station by `vif->cfg.ap_addr`, prepares peer assoc, sets HE MU mode, sends WMI peer assoc, waits for `peer_assoc_done`, configures SMPS, brings vdev up, optionally authorizes the BSS peer if datapath peer is already authorized, sends OBSS SPR config, and stops 11d scan for STA vdevs.
- `ath12k_mac_station_assoc()` is used for AP/Mesh/ADHOC peer association. It sends WMI peer assoc, updates bandwidth state, applies fixed-rate peer params when exactly one VHT/HE/EHT rate is selected, configures SMPS, updates RTS/CTS for legacy stations, and applies AP U-APSD PS params.
- `ath12k_mac_station_disassoc()` reverses legacy-station accounting and RTS/CTS mode.

### Scan Flow

The scan path supports multi-radio scan splitting:

- `ath12k_mac_select_scan_device()` selects an `ath12k` radio by center frequency and radio `freq_range`.
- `ath12k_mac_find_link_id_by_ar()` reuses an already created link on the selected radio or chooses a scan-only link id from `ATH12K_SCAN_LINKS_MASK`.
- `ath12k_mac_initiate_hw_scan()` ensures the scan vdev exists on the selected radio, transitions `ar->scan.state` from idle to starting under `data_lock`, builds `ath12k_wmi_scan_req_arg`, starts WMI scan, arms timeout work, and optionally starts 11d scan tracking.
- `ath12k_mac_op_hw_scan()` partitions the mac80211 scan request by radio; if any partition fails, it aborts and removes scan-only vdevs so mac80211 sees one coherent failure.
- `ath12k_scan_stop()`, `ath12k_scan_abort()`, `ath12k_scan_timeout_work()`, `__ath12k_mac_scan_finish()`, and `ath12k_scan_vdev_clean_work()` complete/abort scans, clean scan vdevs, report scan completion once all partner radios are done, and reset scan fields.

### Key Handling

Key installation is staged around firmware ordering and vdev availability:

- `ath12k_install_key()` maps mac80211 ciphers to WMI ciphers, sets IV/tailroom flags, handles raw mode, and uses `install_key_done` completion. For STA group keys, it caches GTKs until pairwise key install succeeds because firmware requires PTK before GTK.
- `ath12k_mac_set_key()` validates that the peer exists, installs/removes the WMI key, configures datapath PN replay, updates datapath peer key pointers and encryption types, and adjusts station PN type.
- `ath12k_mac_op_set_key()` handles IGTK-in-software, key index validation, MLO pairwise key installation across all active links, single-link station keys, and link-key caching when the link vdev is not yet created.
- `ath12k_clear_peer_keys()` removes all datapath-tracked keys for a peer before mac80211 destroys key objects.

### Station And MLO Flow

Station lifecycle is split between a global mac80211 station callback and per-link handling:

- `ath12k_mac_op_sta_state()` allocates `ath12k_dp_peer` and initial `ath12k_link_sta` on NOTEXIST-to-NONE, handles ML peer id allocation, optionally selects active links before STA association, dispatches per-link transitions to `ath12k_mac_handle_link_sta_state()`, updates firmware active/inactive link state after authorization, and deletes datapath peers on station removal.
- `ath12k_mac_handle_link_sta_state()` maps mac80211 state transitions to `ath12k_mac_station_add()`, `ath12k_mac_station_remove()`, `ath12k_mac_station_assoc()`, `ath12k_mac_station_authorize()`, `ath12k_mac_station_unauthorize()`, and `ath12k_mac_station_disassoc()`.
- `ath12k_mac_station_add()` increments station counters, updates the link-sta rhash, creates firmware peer, enables mesh 4addr if needed, sets up datapath peer, and may trigger delayed vdev start for platforms requiring it.
- `ath12k_mac_station_remove()` cancels rate-control work, disassociates/stops STA vdevs, cleans datapath/WMI peers for non-MLO stations, updates counters/rhash, and frees link STA storage for MLO-valid links.
- `ath12k_mac_change_sta_links()` adds new MLO link stations but intentionally ignores link removal because firmware removes all link STAs with ML STA delete.
- MLO active-link logic compares channels against DBS/SBS hardware frequency-range capabilities, keeps the association link active, and selects one partner link preferring SBS, then DBS, then first useful link.

### Rate Control And Fixed Rates

- Bitrate masks are counted for VHT/HE/EHT by hweighting per-NSS MCS masks.
- Single fixed VHT/HE/EHT rates are sent through `WMI_PEER_PARAM_FIXED_RATE` with an ath12k hardware rate code. HE/EHT helpers validate NSS against peer RX NSS.
- `ath12k_sta_rc_update_wk()` reacts to queued rate-control changes. For bandwidth upgrade it sends phymode then channel width; for downgrade it sends channel width then phymode to avoid firmware crashes. It separately updates NSS and SMPS and may rerun peer assoc when supported rates change and no single fixed rate applies.
- `ath12k_mac_op_link_sta_rc_update()` collects changed BW/NSS/SMPS under RCU and datapath lock, stores pending changes under `ar->data_lock`, and queues wiphy work.

### Capability And Antenna Setup

- `ath12k_create_ht_cap()`, `ath12k_create_vht_cap()`, `ath12k_mac_copy_he_cap()`, and `ath12k_mac_copy_eht_cap()` translate firmware pdev/band capabilities into mac80211 advertised HT/VHT/HE/EHT capabilities.
- Mesh capability filters remove unsupported HE/EHT MAC/PHY features.
- HE/EHT PPE threshold helpers repack firmware PPE fields into ieee80211 capability bitstreams.
- `ath12k_mac_setup_ht_vht_cap()` and `ath12k_mac_setup_sband_iftype_data()` populate `ar->mac.sbands[]` and per-iftype capability data for 2 GHz, 5 GHz, and 6 GHz where supported.
- `__ath12k_set_antenna()` validates/minimizes requested chain masks, programs WMI TX/RX chain-mask params when hardware is on/restarted, updates chain counts, and reloads advertised capabilities.

### Management Over WMI

- `ath12k_mac_mgmt_tx()` enqueues management frames to `ar->wmi_mgmt_tx_queue`, enforces queue limits, drops probe responses when pending management TX exceeds a threshold, increments `num_pending_mgmt_tx`, and schedules `wmi_mgmt_tx_work`.
- `ath12k_mgmt_over_wmi_tx_work()` resolves `vif` and link id from `ATH12K_SKB_CB`, optionally fills driver-provided management elements, and submits through `ath12k_mac_mgmt_tx_wmi()` if the vdev is allocated.
- `ath12k_mac_mgmt_tx_wmi()` allocates an idr buffer id, appends MIC tailroom for certain protected management frames when hardware encryption is involved, DMA maps the skb, and calls `ath12k_wmi_mgmt_send()`.
- Completion/error cleanup uses `ath12k_mac_tx_mgmt_free()`, `ath12k_mac_tx_mgmt_pending_free()`, `ath12k_mac_vif_txmgmt_idr_remove()`, `ath12k_mgmt_over_wmi_tx_drop()`, and `ath12k_mgmt_over_wmi_tx_purge()`.
- `ath12k_mac_mgmt_action_frame_fill_elem_data()` patches Radio Measurement Link Measurement Request/Report transmit power fields unless software crypto protected frames make modification unsafe.

## State Mutated In This Chunk

- Per-radio `struct ath12k`: `max_tx_power`, min/limit txpower fields, `txpower_scale`, `allocated_vdev_map`, `free_vdev_map`, `num_created_vdevs`, `num_started_vdevs`, `monitor_vdev_id`, `monitor_vdev_created`, `monitor_started`, `num_peers`, `num_stations`, scan state, scan channel/ROC fields, firmware stats completions, cached channel tx power, chain masks/counts, management TX queues/idrs/counters, and CAC flag.
- Per-link VIF `struct ath12k_link_vif`: `ahvif`, `link_id`, list/work initializers, station counts, bitrate masks, `is_created`, `is_started`, `is_up`, BSSID, beacon interval/DTIM, txpower, MBSSID/security flags, `beacon_prot`, RTS/CTS mode, cached PTK/GTK ordering state, WMM params, puncturing bitmap, CSA flag, and STA assoc-link markers.
- Per-vif `struct ath12k_vif`: MLO `links_map`, RCU link pointers, AP SSID/hidden SSID/noa data owner fields, STA PS/U-APSD state, cache entries for BSS/tx/key settings before vdev creation, vdev type/subtype, and aid.
- Per-link STA `struct ath12k_link_sta`: logical link index, link id, peer address, `arvif`, `ahsta`, assoc-link flag, WMI bandwidth/current previous bandwidth, NSS, SMPS, pending RC change mask, and peer NSS.
- Per-station `struct ath12k_sta`: `links_map`, `free_logical_link_idx_map`, `ml_peer_id`, `assoc_link_id`, state, `pn_type`, and backpointer to `ahvif`.
- Datapath peer state: rhash entries, `dp_peers[]`, `dp_peers_list`, link-peer lists, peer key pointers/indexes/security types, authorization state, and station pointer ownership.

## Dependencies

This chunk depends heavily on:

- mac80211/cfg80211 APIs for vif/sta/link state, beacon templates, scan completion, station iteration, BSS lookup, active links, channel contexts, key flags, and capability structures.
- ath12k WMI APIs for vdev start/stop/up/down/delete, peer create/delete/assoc/params, scan start/stop, beacon templates, P2P/FILS/probe response templates, pdev/vdev params, stats requests, TWT, OBSS/SRG, MLO link active commands, WMM, station PS, install key, management send, and chain masks.
- ath12k datapath helpers for peer setup/cleanup/delete, link-peer rhash operations, PN replay config, encryption-type conversion, MIC length lookup, RX TID cleanup, and peer id mapping.
- ath12k peer/regulatory/debug/core helpers such as `ath12k_peer_create()`, `ath12k_peer_delete()`, `ath12k_peer_ml_alloc()`, `ath12k_peer_mlo_link_peers_delete()`, `ath12k_reg_handle_chan_list()`, `ath12k_fw_stats_reset()`, logging, and firmware service/capability fields.
- Kernel synchronization primitives: wiphy lock assertions, RCU, spinlocks, completions, delayed work, wiphy work, idr, skb queues, DMA mapping, atomics, wait queues, and list iteration.

## Risks And Edge Cases

- Many helpers rely on caller-held wiphy or RCU locks and use `WARN_ON()` rather than hard recovery. Wrong lock context or stale link pointers can become NULL dereferences in paths that dereference after warnings.
- The chunk frequently assumes `arvif->ar` is valid once a link exists. Several paths check this, but others call through cached link objects after vdev deletion windows.
- Scan splitting creates scan-only vdevs and moves link vifs between radios. Failure cleanup is careful but complex; stale `ar->scan.arvif`, pending `scan.vdev_clean_wk`, or scan timeout work can interact with interface removal.
- `ath12k_mac_op_set_key()` returns success after iterating MLO links even if an earlier link key install failed because it breaks but then returns `0` in the MLO branch. This may hide partial key-install failure.
- GTK caching in `ath12k_install_key()` stores a WMI install argument with pointers to mac80211 key memory. It assumes the cached group key remains valid until pairwise key installation triggers immediate replay.
- `ath12k_mac_op_sta_set_txpwr()` uses link id 0 with a TODO and does not explicitly validate `arvif`/`arsta` before dereference, so nonzero-link or missing-link station cases are risky.
- `ath12k_conf_tx_uapsd()` has no default case in the AC switch, so an invalid AC may leave `value` uninitialized before use. The caller normally passes mac80211 AC values.
- Several MLO paths are intentionally incomplete or firmware-limited: link removal is not handled in `change_sta_links()`, active-link activation timing is a FIXME, multi-device MLO link selection is simplified, and `can_activate_links()` always returns true.
- Phymode and bandwidth transitions require ordering to avoid firmware crashes; future changes to rate-control update order are high risk.
- Capability construction filters or overrides firmware capability fields. Incorrect chain-mask shifts or unsupported 320/160 MHz NSS ratios could lead to advertised capability mismatches.
- Management TX queue accounting depends on every completion/error path decrementing `num_pending_mgmt_tx`; skipped WMI completion or idr cleanup issues can block `txmgmt_empty_waitq`.
- The chunk boundary truncates `ath12k_mac_add_p2p_noa_ie()` before its body, so P2P NoA mutation behavior is unresolved here.

## Unresolved Cross-Chunk References

Definitions outside this chunk but called or forward-declared here include:

- `ath12k_start_vdev_delay()` is forward-declared in this chunk and called from station-add flow; implementation is outside this range.
- `ath12k_mac_stop()`, `ath12k_mac_vdev_create()`, and `ath12k_mac_vdev_delete()` are forward-declared early and used by monitor/interface/scan/station flows; their definitions are after line 9390.
- `ath12k_mac_11d_scan_start()`, `ath12k_mac_11d_scan_stop()`, and `ath12k_mac_11d_scan_stop_all()` are called in scan, interface removal, vdev/BSS association, and 11d state flows; definitions are outside this chunk.
- `ath12k_mac_fill_reg_tpc_info()` is referenced indirectly by TPC support and later channel/vdev start logic but is not defined in this chunk.
- `ath12k_mac_drain_tx()`, start/stop mac80211 hardware callbacks, vdev creation/deletion details, interface add/remove, channel-context assign/switch/unassign, bitrate-mask callback, survey/statistics callbacks, remain-on-channel, rekey, registration/allocation, and keepalive helpers appear after line 9390.
- `ath12k_mac_add_p2p_noa_ie()` starts at lines 9389-9390 but its implementation and export are beyond the requested range.
- Numerous WMI, DP, peer, regulatory, and debug helpers are declared in included headers or other source files, so their locking/completion side effects must be verified in adjacent research chunks or separate file reports.


### chunk_f195ca853cce_0002 lines 9391-15245

# Chunk Research: chunk_f195ca853cce_0002

Source: `sources/linux/drivers/net/wireless/ath/ath12k/mac.c`
Line range: 9391-15245

## Scope Notes

This chunk starts inside the tail of `ath12k_mac_add_p2p_noa_ie()` and covers the late MAC-layer implementation: TX link/address selection, radio start/stop, vdev/interface lifecycle, channel context handling, regulatory TPC, bitrate masks, survey/statistics, ROC, channel/rate setup, wiphy registration, MLO group setup/teardown, mac80211 hw allocation/destruction, and STA keepalive. It does not include the earlier definitions for many helpers used here, nor the final per-file merged report.

## APIs and Entry Points

- Exported TX/MLO helpers: `ath12k_mac_add_p2p_noa_ie()`, `ath12k_mlo_mcast_update_tx_link_address()`, `ath12k_mac_get_tx_link()`.
- Core lifecycle mac80211 ops: `ath12k_mac_op_start()`, `ath12k_mac_op_stop()`, `ath12k_mac_op_add_interface()`, `ath12k_mac_op_remove_interface()`, `ath12k_mac_op_update_vif_offload()`, `ath12k_mac_op_configure_filter()`, `ath12k_mac_op_get_antenna()`, `ath12k_mac_op_set_antenna()`.
- Aggregation/channel ops: `ath12k_mac_op_ampdu_action()`, `ath12k_mac_op_add_chanctx()`, `ath12k_mac_op_remove_chanctx()`, `ath12k_mac_op_change_chanctx()`, `ath12k_mac_op_assign_vif_chanctx()`, `ath12k_mac_op_unassign_vif_chanctx()`, `ath12k_mac_op_switch_vif_chanctx()`.
- Runtime controls: `ath12k_mac_op_set_rts_threshold()`, `ath12k_mac_op_set_frag_threshold()`, `ath12k_mac_wait_tx_complete()`, `ath12k_mac_op_flush()`, `ath12k_mac_op_set_bitrate_mask()`, `ath12k_mac_op_reconfig_complete()`, `ath12k_mac_op_get_survey()`, `ath12k_mac_op_sta_statistics()`, `ath12k_mac_op_link_sta_statistics()`, `ath12k_mac_op_remain_on_channel()`, `ath12k_mac_op_cancel_remain_on_channel()`, `ath12k_mac_op_set_rekey_data()`.
- Registration/allocation APIs: `ath12k_mac_register()`, `ath12k_mac_unregister()`, `ath12k_mac_allocate()`, `ath12k_mac_destroy()`, `ath12k_mac_mlo_setup()`, `ath12k_mac_mlo_teardown()`, `ath12k_mac_vif_set_keepalive()`.
- Important static helpers in this range include vdev creation/deletion/start/restart plumbing, MBSSID argument setup, 11d scan start/stop, channel switch iteration, 6 GHz TPC calculations, bitrate-mask validation/programming, interface-combination allocation/cleanup, per-radio channel/rate setup, and `ath12k_mac_hw_register()`.

## Control Flow

### TX Link and Address Translation

- `ath12k_mac_add_p2p_noa_ie()` appends AP P2P NoA data to probe responses only, protected by `ar->data_lock`; it uses `pskb_expand_head(..., GFP_ATOMIC)` and silently skips appending on allocation failure.
- `ath12k_mlo_mcast_update_tx_link_address()` rewrites 802.11 header address 2 from `vif->link_conf[link_id]->addr` unless the packet is hardware 802.11-encapped.
- `ath12k_mac_get_tx_link()` chooses a transmit link for non-station, non-MLO STA, and MLO STA cases. For non-MLO peers on an MLO AP path it forces the peer default link and rewrites A2/A3. For MLO peers it sends data and HW-encap frames to `ahsta->assoc_link_id` for firmware link selection, while management frames may be translated to per-link RA/TA/BSSID addresses using `sta->link[link]` and `vif->link_conf[link]`.

### Radio Start and Stop

- `ath12k_mac_op_start()` drains existing TX, transitions `ah->state` from `OFF` to `ON` or `RESTARTING` to `RESTARTED`, and starts every radio under `ah->hw_mutex`. Invalid states reset to `OFF` and return `-EINVAL`.
- `ath12k_mac_start()` configures firmware pdev params for PMF QoS, dynamic bandwidth, ARP AC override, DFS phyerr offload, PPDU stats, mesh multicast, antenna masks, channel list, monitor status filter, LRO config, and optional idle power save. It resets per-radio vdev/peer counters and publishes `ab->pdevs_active[ar->pdev_idx]` via RCU.
- On start failure after earlier radios succeeded, `ath12k_mac_op_start()` calls `ath12k_mac_stop()` for already-started radios in reverse.
- `ath12k_mac_op_stop()` drains TX, sets state `OFF`, and stops each radio.
- `ath12k_mac_stop()` disables monitor status filtering, clears CAC, cancels scan/regulatory/rfkill/11d work, completes pending 11d waits, frees PPDU stats and pending regulatory channel-list args, removes the RCU active pdev pointer, synchronizes RCU, and zeroes pending management TX.

### VDEV and Interface Lifecycle

- `ath12k_mac_op_add_interface()` only initializes `ath12k_vif`/default link state, default queues, UAPSD support, and WMI vdev type/subtype. Vdev creation is intentionally deferred until channel assignment or scan, because multi-radio/MLO placement is not known at add-interface time.
- `ath12k_mac_assign_vif_to_vdev()` selects an `ath12k` radio from `ctx`, cleans up scan vdevs on matching radios, handles reassignment if an unstarted vdev exists on another radio, assigns/creates a link vif, and flushes cached BSS/TX/key configuration after creation.
- `ath12k_mac_vdev_create()` allocates a vdev ID from `ab->free_vdev_map`, copies the link or vif address to `arvif->bssid`, creates the WMI vdev, updates per-radio/global vdev maps, links `arvif` into `ar->arvifs`, sets offload modes and NSS, initializes DP link-vif fields, then runs type-specific setup:
  - AP: may create a DP peer, creates a firmware default peer, configures kickout, and stops all 11d scans.
  - STA: programs wake/PS parameters and may move 11d state to `PREPARING`.
  - Monitor: marks monitor vdev state.
- `ath12k_mac_vdev_delete()` sends WMI vdev delete, waits for completion, frees vdev maps, clears monitor state, removes list membership, cleans peers/key cache/management TX references, releases DP bank profile, recalculates txpower, and clears `arvif->ar`.
- `ath12k_mac_op_remove_interface()` releases all cached link configs, aborts any active scan tied to the link, calls earlier-chunk link-interface removal, and unassigns each created link-vif.

### 11d, Offload, and RFKill

- `ath12k_mac_update_vif_offload()` programs TX encap and RX decap WMI vdev params from `vif->offload_flags`, raw-mode state, and interface type; unsupported failures clear the mac80211 offload flag.
- `ath12k_mac_11d_scan_start()` starts firmware 11d scan only when no user regdom exists, no 11d scan is already active, firmware advertises 11d offload, and no AP vdev is active on the SoC. It completes `completed_11d_scan` if `PREPARING` cannot become `RUNNING`.
- `ath12k_mac_11d_scan_stop()` and `_stop_all()` stop active 11d scans and reset scan state/completions.
- `ath12k_mac_rfkill_config()` encodes GPIO pin/config/active level into `WMI_PDEV_PARAM_HW_RFKILL_CONFIG`; `ath12k_mac_rfkill_enable_radio()` toggles `WMI_PDEV_PARAM_RFKILL_ENABLE`.

### Channel Context and VDEV Start

- `ath12k_mac_op_add_chanctx()` and `_remove_chanctx()` map a channel context to a radio, update `ar->rx_channel` under `data_lock`, and invalidate `ar->chan_tx_pwr`.
- `ath12k_mac_vdev_start_restart()` builds a `wmi_vdev_start_req_arg` from mac80211 channel context, link config, MBSSID metadata, AP radar/passive flags, MLO partner info, and stream counts. It sends WMI start/restart, waits for setup completion, optionally sends 6 GHz TPC power, increments `num_started_vdevs`, marks CAC running for usable DFS AP contexts, and applies TX beamforming config.
- `ath12k_mac_check_down_grade_phy_mode()` downgrades EHT phymodes to HE if the current iftype lacks EHT capability in the per-band iftype data.
- `ath12k_mac_mlo_get_vdev_args()` adds started partner links to WMI ML args when starting a multilink vdev; it uses `ahvif->links_map`, per-link `link_conf`, partner vdev IDs, hw link IDs, and link addresses.
- `ath12k_mac_update_vif_chan()` handles channel width/radar/puncturing changes or channel switches. Started and up vdevs use restart; down vdevs stop/start. It updates STA peer puncturing width, defers AP VDEV_UP during CSA until beacon templates are current, otherwise refreshes beacon templates and sends VDEV_UP. Internal monitor vdevs are restarted after non-monitor channel moves.
- `ath12k_mac_op_assign_vif_chanctx()` assigns/creates a link vdev, parses 6 GHz STA TPE if needed, handles delayed vdev-start targets, starts monitor vdevs through monitor-specific helpers, or starts ordinary vdevs.
- `ath12k_mac_op_unassign_vif_chanctx()` does not delete the vdev. It stops monitor vdevs, disassociates and stops non-STA/non-monitor vdevs, resets STA 11d `PREPARING` state, and aborts a running scan associated with the link.
- `ath12k_mac_op_switch_vif_chanctx()` rejects cross-radio switches and delegates same-radio changes to `ath12k_mac_update_vif_chan()`.

### Regulatory TPC and Channel Tables

- 6 GHz TPC helpers compute power level counts, lowest channel center frequency, EIRP/PSD segment frequencies, and per-segment max power.
- `ath12k_mac_parse_tx_pwr_env()` parses `bss_conf->tpe` for a regulatory client type and fills `arvif->reg_tpc_info` as PSD or non-PSD power, capping counts to 320 MHz/mac limits.
- `ath12k_mac_fill_reg_tpc_info()` combines local regulatory channel power, AP TPE, local power constraint, firmware max allowed power, PSD/EIRP conversion, and AP power type into WMI TPC payload state.
- `ath12k_mac_setup_channels_rates()` duplicates static 2/5/6 GHz channel/rate tables per radio, disables channels outside firmware/regulatory frequency ranges, merges split-MAC bands into common wiphy bands, updates `ar->freq_range`, and sets `ah->use_6ghz_regd` when 6 GHz is present.

### Runtime Controls, Rates, and Statistics

- RTS threshold updates are applied as WMI vdev params to one radio or all radios. All-radio failure attempts to restore previous per-radio thresholds.
- Fragmentation threshold always returns `-EOPNOTSUPP`, documenting that firmware does not support reliable fragmentation and mac80211 software fragmentation is unsuitable.
- Flush waits for DP data pending count and management TX pending count, unless mac80211 requested drop. VIF-scoped flush walks `ahvif->links_map`.
- Bitrate mask handling distinguishes single legacy rate, single NSS full-rate masks, and fixed VHT/HE/EHT MCS cases. It programs WMI fixed-rate/NSS/LDPC/GI/LTF params and queues station rate-control updates or disables peer fixed-rate overrides.
- Reconfig completion on restart moves `RESTARTED` to `ON`, wakes queues, reapplies current country if needed, completes reset accounting, and forces STA disconnects for active infrastructure STA vdevs to avoid PN mismatch.
- Survey retrieval maps a flat channel index across 2/5/6 GHz bands, fetches fresh BSS channel info when possible, copies `ar->survey[idx]`, and marks in-use channel.
- STA statistics pull DP peer rate/duration/retry stats, optional firmware RSSI stats, chain RSSI, noise-floor conversion, and link-specific stats for MLO link station reporting.
- ROC creates or reuses a scan vdev on the selected radio, sets scan state to ROC, sends a one-channel passive scan with dwell/max time, waits for on-channel completion, and schedules scan timeout. Cancel clears ROC notify, aborts scan, cancels timeout, and flushes cleanup work.
- Rekey data copies KCK/KEK and big-endian replay counter into per-vif offload state.

### Registration, Allocation, and MLO

- Interface-combination setup builds per-radio and global `ieee80211_iface_combination` structures, optionally exposing `wiphy->radio` entries for multi-radio wiphys. Cleanup frees nested limits and arrays.
- `ath12k_mac_hw_register()` loops radios to set MAC addresses, channel/rate/capability state, max stations, antenna masks, raw/monitor/6 GHz flags, and MBSSID capacity. It then fills wiphy/mac80211 capabilities, MLO flags/caps when `ag->mlo_capable`, cipher suites, ext features, queue sizing, offload support, regulatory init, WoW init, boot regulatory completions, `ieee80211_register_hw()`, post-register regd/current-country updates, firmware stats, and debugfs.
- Error paths in `ath12k_mac_hw_register()` unregister hw if needed, clean interface combinations, clean per-radio registration allocations, and clear `SET_IEEE80211_DEV`.
- `ath12k_mac_setup()` initializes per-radio WMI pointer, chainmask counts, scan/11d state, locks, lists, completions, works, management TX queue, and monitor flags.
- `__ath12k_mac_mlo_setup()` builds partner link IDs from every device/radio in `ath12k_hw_group`, excluding self, sends WMI MLO setup, and waits for completion. Teardown skips recovery and avoids WMI teardown when there are no partner links.
- `ath12k_mac_mlo_setup()` walks all allocated hw/radios and rolls back earlier setup on failure; `ath12k_mac_mlo_teardown()` walks all and logs teardown failures.
- `ath12k_mac_allocate()` counts radios across devices, sets each device's default vdev bitmap and channel counter frequency, groups all radios into one `ieee80211_hw` when MLO-capable or one radio per hw otherwise, allocates hw objects, records them in `ag`, and rolls back created hw objects on failure.
- `ath12k_mac_destroy()` clears each pdev's `ar` pointer, frees each mac80211 hw, and clears group hw slots.
- `ath12k_mac_vif_set_keepalive()` sends WMI STA keepalive only for STA vdevs when firmware advertises the service.

## State and Synchronization

- Wiphy lock is asserted for nearly all mac80211 callbacks and many helpers; `ah->hw_mutex` serializes hw start/stop state transitions and per-radio start/stop.
- `ar->data_lock` protects mutable per-radio data such as AP NoA, `ar->arvifs` list updates in create/delete, scan fields, `rx_channel`, PPDU/regulatory queues, and station changed bits.
- RCU/wiphy dereference is used for `vif->link_conf[]`, `sta->link[]`, `ahvif->link[]`, and active pdev publication/removal. `ath12k_mac_stop()` calls `synchronize_rcu()` after clearing `pdevs_active`.
- Completion objects coordinate WMI asynchronous operations: vdev setup/delete, MLO setup, 11d scan, survey requests, peer delete, install key, scan phases, and regulatory updates.
- Global/per-radio resource maps include `ab->free_vdev_map`, `ar->allocated_vdev_map`, `ab->free_vdev_stats_id_map`, `ar->num_created_vdevs`, `ar->num_started_vdevs`, `ar->num_peers`, monitor flags, scan state, 11d state, and regulatory power structs.
- DP state touched here includes `ah->dp_hw` peer list/lock, per-base DP peer list, TX descriptor used lists, vdev bank profile release, `ar->dp.num_tx_pending`, peer rate/RSSI stats, and AP DP peer creation.

## Dependencies

- mac80211/cfg80211 APIs: `ieee80211_alloc_hw()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, channel context callbacks, station iteration, wiphy locks/radios/features, survey/station info fields, remain-on-channel scans, MBSSID/MLO link configuration, TPE parsing fields, and regulatory channel helpers.
- WMI layer: pdev/vdev set params, vdev create/delete/start/up, peer params, 11d scan commands, MLO setup/teardown, STA keepalive, BSS channel survey, current-country, WoW, RFKill, TPC power, and firmware service maps.
- DP layer: RX monitor filter setup, PPDU stats request/list, TX flush wait queues, AMPDU start/stop, peer create/delete/find, peer rate/stat collection, vdev TX attach, bank profile release, and descriptor reference cleanup.
- Earlier `mac.c` helpers are required for channel/radio selection, vif/link allocation and removal, peer association/disassociation, scan start/stop/complete, key setting/cache, beacon templates, TX power recalculation, antenna setting, capability setup, bitrate MCS counters/max-NSS helpers, and monitor vdev operations.
- Other ath12k modules provide regulatory data, hardware params, core max station/peer limits, debugfs filters/register, firmware stats, group mappings, and hardware pdev/radio metadata.

## Risks and Edge Cases

- The line range begins mid-function, so callers/signature context for `ath12k_mac_add_p2p_noa_ie()` is cross-chunk.
- `ath12k_mac_vdev_create()` returns immediately on `ath12k_wmi_vdev_create()` failure instead of going through the common `err` label. At that point `arvif->ar` and `arvif->vdev_id` have already been assigned, while maps/list membership are not yet updated. Consumers must tolerate a failed create leaving partial fields until reassignment.
- Vdev cleanup symmetry is complex: WMI vdev create/delete, peer create/delete, DP peer creation, list membership, vdev/stat bitmaps, monitor flags, DP bank profile, key cache, TX management IDR references, and txpower recalculation are spread across several labels/functions.
- 6 GHz TPC helpers dereference channels returned by `ieee80211_get_channel()` without local NULL checks. This assumes the computed center frequencies always correspond to registered channels for the wiphy.
- `ath12k_mac_fill_reg_tpc_info()` reads `bss_conf` from `ath12k_mac_get_link_bss_conf()` without checking NULL in this chunk, unlike several other link-conf users.
- `ath12k_mac_parse_tx_pwr_env()` uses bitwise `|` for boolean validity aggregation. It works for boolean-like fields but is visually easy to misread during translation.
- `ath12k_mac_setup_channels_rates()` has a suspicious cleanup assignment in the 5 GHz split-MAC error path: after freeing the 6 GHz channel array, it sets `ar->mac.sbands[NL80211_BAND_2GHZ].channels = NULL` again rather than clearing the 6 GHz pointer.
- Several multi-radio operations aggregate or expose max capabilities across radios, but some runtime paths still use radio 0 or `deflink` only (`configure_filter`, ROC cancel, set rekey data, bitrate mask setup). Cross-chunk validation is needed to know whether this is intentional for non-MLO-only paths or incomplete MLO support.
- `ath12k_mac_get_tx_link()` assumes data/HW-encap MLO STA frames can be sent through the association link and leaves link selection/address translation to firmware. Any firmware contract change would affect TX correctness.
- `ath12k_mac_mlo_setup()` rollback uses nested loop variables after a failed `for_each_ar()` loop; the reverse teardown loop depends on the current values of `i` and `j` at failure and should be preserved carefully.
- `ath12k_mac_11d_scan_start()` can complete `completed_11d_scan` from the common `fin` path when it cannot actually start. Callers waiting on `PREPARING` must interpret completion with state reset to `IDLE`.
- `ath12k_mac_op_set_rts_threshold()` restores previous thresholds only for radios before the failed one; the failed radio may have partially applied params before returning an error from `ath12k_set_vdev_param_to_all_vifs()`.
- `ath12k_mac_op_remain_on_channel()` may create/reuse scan vdev state and then hit allocation or scan-start failures; scan state is reset on scan-start failure, but newly created scan vdevs are retained by design as an optimization.
- Monitor support is advertised then masked after `ieee80211_register_hw()` when unsupported, explicitly accepting a brief race window.
- Many WMI calls log warnings but continue (`ath12k_mac_update_vif_offload()`, RTS threshold per-vdev setup during create, TPC send after start, TXBF config), so partial firmware programming is a normal visible outcome.

## Unresolved Cross-Chunk References

- Earlier chunk definitions needed for full behavior: `ath12k_mac_get_link_bss_conf()`, `ath12k_mac_get_tx_arvif()`, `ath12k_mac_is_ml_arvif()`, `ath12k_mac_assign_link_vif()`, `ath12k_mac_unassign_link_vif()`, `ath12k_mac_remove_link_interface()`, `ath12k_mac_select_scan_device()`, `ath12k_mac_find_link_id_by_ar()`, `ath12k_get_ar_by_ctx()`, `ath12k_get_ar_by_vif()`, `ath12k_mac_get_ar_by_chan()`, monitor vdev helpers, scan helpers, beacon-template helpers, txpower/key/cache helpers, station/peer association helpers, and bitrate MCS counting/max-NSS helpers.
- WMI event handlers that complete `vdev_setup_done`, `vdev_delete_done`, `mlo_setup_done`, `bss_survey_done`, scan completions, peer delete, install key, and regulatory completions are outside this chunk.
- Struct definitions for `ath12k`, `ath12k_hw`, `ath12k_base`, `ath12k_vif`, `ath12k_link_vif`, `ath12k_sta`, `ath12k_link_sta`, DP peer/link-vif structs, WMI args, hardware params, and regulatory/TPC structs are outside this chunk.
- The mac80211 ops table that wires these exported callbacks to the kernel is outside this line range.
- The source of firmware service flags and hardware params (`svc_map`, `hw_params`, `pdev->cap`, `hal_reg_cap`, group MLO capabilities) is outside this chunk.
- Actual DP/WMI implementations for monitor filters, vdev/peer commands, scans, RFKill, TPC, MLO, WoW, keepalive, firmware stats, and channel survey are outside this file chunk.

