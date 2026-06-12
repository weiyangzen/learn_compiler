# Research: sources/linux/drivers/net/wireless/ath/ath11k/mac.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3a774959b024_0001: lines 1-9718
- chunk_a9fdade163bb_0002: lines 9719-10896

## Synthesized Findings

### chunk_3a774959b024_0001 lines 1-9718

# Chunk Research: chunk_3a774959b024_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath11k/mac.c`
Line range: 1-9718

## Scope

This chunk contains most of the ath11k mac80211 integration layer before station lifecycle callbacks and final registration/setup code. It defines static channel/rate/capability tables, conversion helpers, monitor vdev control, beacon template handling, peer association argument construction, BSS and scan callbacks, key handling, rate-control update paths, interface/vdev/channel-context start-stop logic, survey/statistics helpers, IPv6 offload address collection, GTK rekey data storage, BIOS SAR programming, cancel-remain-on-channel, and the first state update inside remain-on-channel setup.

The chunk ends inside `ath11k_mac_op_remain_on_channel()`, immediately after setting `ar->scan.state = ATH11K_SCAN_STARTING`; the rest of that function and station add/remove/state callbacks are outside this chunk.

## APIs And Entry Points

### Exported or externally visible helpers

- `ath11k_mac_phy_he_ru_to_nl80211_he_ru_alloc()`, `ath11k_mac_he_ru_tones_to_nl80211_he_ru_alloc()`, `ath11k_mac_he_gi_to_nl80211_he_gi()`, `ath11k_mac_bw_to_mac80211_bw()`, and `ath11k_mac_mac80211_bw_to_ath11k_bw()` translate firmware/DP rate metadata into mac80211 or ath11k enums.
- `ath11k_mac_hw_ratecode_to_legacy_rate()`, `ath11k_mac_bitrate_to_idx()`, and `ath11k_mac_hw_rate_to_idx()` map legacy hardware rate codes, preambles, and bitrate tables.
- `ath11k_mac_get_arvif()`, `ath11k_mac_get_arvif_by_vdev_id()`, `ath11k_mac_get_ar_by_vdev_id()`, `ath11k_mac_get_ar_by_pdev_id()`, `ath11k_mac_get_vif_up()`, `ath11k_mac_get_target_pdev_id_from_vif()`, and `ath11k_mac_get_target_pdev_id()` locate radios or vifs from vdev/pdev ids and active interface state.
- `ath11k_mac_peer_cleanup_all()` tears down all peers for a radio by cleaning RX TIDs, removing peer hash entries, deleting list nodes, and resetting peer/station counters.
- `ath11k_mac_bcn_tx_event()`, `ath11k_mac_handle_beacon()`, and `ath11k_mac_handle_beacon_miss()` bridge firmware/DP beacon events into mac80211 color-change, beacon-loss, and delayed connection-loss behavior.
- `__ath11k_mac_scan_finish()`, `ath11k_mac_scan_finish()`, `ath11k_mac_fw_stats_request()`, `ath11k_mac_drain_tx()`, `ath11k_mac_wait_tx_complete()`, `ath11k_mac_11d_scan_start()`, `ath11k_mac_11d_scan_stop()`, `ath11k_mac_11d_scan_stop_all()`, and `ath11k_mac_fill_reg_tpc_info()` are available to other ath11k compilation units.

### mac80211 operation callbacks implemented in this chunk

The chunk implements many callbacks intended for the later `struct ieee80211_ops` table, though the table itself is outside this range:

- Lifecycle/config: `ath11k_mac_op_start()`, `ath11k_mac_op_stop()`, `ath11k_mac_op_config()`, `ath11k_mac_op_reconfig_complete()`.
- Interface/vdev: `ath11k_mac_op_add_interface()`, `ath11k_mac_op_remove_interface()`, `ath11k_mac_op_update_vif_offload()`.
- BSS: `ath11k_mac_op_bss_info_changed()`, `ath11k_mac_op_get_txpower()`, `ath11k_mac_op_set_rekey_data()`.
- Scan/ROC: `ath11k_mac_op_hw_scan()`, `ath11k_mac_op_cancel_hw_scan()`, `ath11k_mac_op_cancel_remain_on_channel()`, and the beginning of `ath11k_mac_op_remain_on_channel()`.
- Keys/security: `ath11k_mac_op_set_key()`.
- Rate/queues: `ath11k_mac_op_sta_rc_update()`, `ath11k_mac_op_conf_tx()`, `ath11k_mac_op_conf_tx_mu_edca()`, `ath11k_mac_op_set_bitrate_mask()`, `ath11k_mac_op_set_rts_threshold()`, `ath11k_mac_op_set_frag_threshold()`, `ath11k_mac_op_flush()`.
- Antenna/aggregation/channel contexts: `ath11k_mac_op_set_antenna()`, `ath11k_mac_op_get_antenna()`, `ath11k_mac_op_ampdu_action()`, `ath11k_mac_op_add_chanctx()`, `ath11k_mac_op_remove_chanctx()`, `ath11k_mac_op_change_chanctx()`, `ath11k_mac_op_assign_vif_chanctx()`, `ath11k_mac_op_unassign_vif_chanctx()`, `ath11k_mac_op_switch_vif_chanctx()`.
- Telemetry/offloads: `ath11k_mac_op_get_survey()`, `ath11k_mac_op_sta_statistics()`, `ath11k_mac_op_ipv6_changed()` when IPv6 is enabled, and `ath11k_mac_op_set_bios_sar_specs()`.

## Static Data And Capability Tables

- `ath11k_2ghz_channels`, `ath11k_5ghz_channels`, and `ath11k_6ghz_channels` define default channel descriptors, including 6 GHz channel 2 at 5935 MHz.
- `ath11k_legacy_rates` defines CCK and OFDM legacy rates and hardware values; derived aliases split 2.4 GHz and 5/6 GHz views.
- `ath11k_phymodes` maps nl80211 band/channel width to WMI phymode, mostly 11ax HE modes for 2/5/6 GHz.
- `ath11k_mac_mon_status_filter_default` configures monitor status TLV filters for MPDU start and PPDU end status.
- `ath11k_smps_map` maps HT SMPS modes to WMI peer MIMO power-save states.

## Control Flow

### Radio start and stop

`ath11k_mac_op_start()` drains pending TX, transitions the radio from OFF to ON or RESTARTING to RESTARTED, waits for reset reconfiguration when needed, and sends a sequence of WMI/PDEV setup commands: PMF QoS, dynamic bandwidth, spoofed probe-request OUI, ARP AC override, DFS phyerr offload, PPDU stats request, mesh multicast enable, antenna masks, regulatory channel list, monitor status ring filters, LRO hash configuration, and optional idle power-save. It resets local vdev/peer counters and publishes the pdev through `pdevs_active`.

`ath11k_mac_op_stop()` drains TX, clears monitor status filters, forces state OFF, cancels scan/channel/reg/11d work, resets 11d preparation state, frees PPDU stats and channel-update queue entries, removes the active pdev RCU pointer, synchronizes RCU, and zeroes the pending management TX counter.

Recovery uses `ath11k_mac_wait_reconfigure()` and `ath11k_mac_op_reconfig_complete()` to coordinate multi-radio reset counts, re-enable country code if needed, wake queues, mark reset completion, and optionally disconnect STA vifs when firmware MAC sequencing requires it.

### Monitor vdev lifecycle

Monitor support is split across creation, start, stop, and deletion helpers. `ath11k_mac_monitor_vdev_create()` allocates a vdev id from `free_vdev_map`, sends `ath11k_wmi_vdev_create()`, sets NSS, recalculates txpower, updates allocation maps/counters, and sets `ATH11K_FLAG_MONITOR_VDEV_CREATED`. Start builds a `wmi_vdev_start_req_arg` from the current chanctx, waits for setup completion, brings the vdev up, then configures HTT monitor rings. Stop reverses vdev up/start state and restores monitor ring configuration; deletion waits for `vdev_delete_done` and frees the id.

`ath11k_mac_op_config()` toggles monitor mode from `IEEE80211_CONF_MONITOR`, creating/starting or stopping/deleting the monitor vdev under `conf_mutex`.

### Interface and vdev creation/removal

`ath11k_mac_op_add_interface()` initializes `struct ath11k_vif`, default bitrate masks, work items, vdev ids, WMI vdev type/subtype, queue mapping, MBSSID creation parameters, and WMI vdev creation. It tracks `allocated_vdev_map`, `free_vdev_map`, `num_created_vdevs`, and the `arvifs` list. AP vdevs also create a self-peer, configure AP keepalive/kickout, and stop 11d scans. STA vdevs initialize STA power-save parameters and may mark 11d preparation. Monitor vdevs set monitor flags. All vdevs get NSS, txpower recalculation, RTS threshold, DP vdev TX attach, optional monitor vdev creation, and 6 GHz regulatory-rule refresh.

`ath11k_mac_op_remove_interface()` cancels vif work, stops spectral support, stops 11d for STA vdevs, deletes AP self-peer, deletes the WMI vdev, cleans monitor flags or unused internal monitor vdevs, removes the vif from `arvifs`, cleans peers, removes pending management frames for that vif, clears vif pointers in DP TX idrs, and recalculates txpower.

### Channel contexts and vdev start/stop

`ath11k_mac_op_add_chanctx()` and `ath11k_mac_op_remove_chanctx()` update `ar->rx_channel`. `ath11k_mac_vdev_start_restart()` builds a WMI vdev-start request from chanctx, vdev beacon/DTIM state, phymode, regulatory power, chain counts, MBSSID flags, AP SSID/radar/passive settings, and DFS region; it sends start/restart, waits for setup completion, sends 6 GHz TPC power when supported, increments started-vdev count for fresh starts, marks CAC running for DFS AP channels, and configures VHT TXBF. `ath11k_mac_vdev_stop()` sends vdev stop, waits for completion, decrements started-vdev count, and clears CAC state.

`ath11k_mac_update_vif_chan()` handles channel switches for all vifs on a ctx. Up vdevs are restarted, beacon templates are refreshed, and vdevs are brought up again. Down but started vdevs are stopped and started. Internal monitor vdevs are restarted after channel changes.

`ath11k_mac_op_assign_vif_chanctx()` starts regular vdevs, delays QCA6390-style starts until peer creation when required, starts monitor vdevs through the monitor path, parses 6 GHz TPE for STA vifs, and starts internal monitor mode if present. `ath11k_mac_op_unassign_vif_chanctx()` stops monitor or regular vdevs, handles delayed-start monitor peer cleanup, may stop internal monitor vdevs when the last non-monitor vdev is leaving, and restarts 11d scans for STA vdevs. `ath11k_mac_op_switch_vif_chanctx()` delegates to `ath11k_mac_update_vif_chan()`.

### Beacon templates, MBSSID, and color changes

Beacon setup uses `ieee80211_beacon_get_template()` or `ieee80211_beacon_get_template_ema_list()` and submits templates with `ath11k_wmi_bcn_tmpl()`. It parses RSN/WPA/P2P IEs to cache `rsnie_present` and `wpaie_present`, sends P2P GO beacon IE to firmware, and removes duplicate P2P vendor IE from the software template. MBSSID/EMA paths locate the transmitting vif via `tx_bss_conf`, parse non-transmitted profiles, set inherited/non-inherited RSN state, and avoid sending templates to already-up non-transmitting APs because firmware can crash.

`ath11k_control_beaconing()` brings AP vdevs down when beaconing is disabled, or installs a template and sends `vdev_up` with BSSID index/indicator when enabled. `ath11k_mac_bcn_tx_event()` advances BSS color change countdown and suppresses duplicate zero-count templates through `bcca_zero_sent` and `do_not_send_tmpl`.

### Peer association and station capabilities

Peer association preparation is layered:

- Basic identity and association id are filled by `ath11k_peer_assoc_h_basic()`.
- Security flags are derived from cached RSN/WPA beacon state or cfg80211 BSS IEs in `ath11k_peer_assoc_h_crypto()`.
- Legacy supported rates are intersected with the vif bitrate mask in `ath11k_peer_assoc_h_rates()`.
- HT, VHT, HE, and 6 GHz HE capability helpers compute max MPDU, MPDU density, STBC/LDPC/SGI, NSS, MCS maps, PPET, TWT requester/responder, 160/80+80 NSS override, and bandwidth flags while respecting bitrate masks.
- `ath11k_peer_assoc_h_phymode()` chooses WMI phymode by band, HE/VHT/HT support, bandwidth, and legacy OFDM/CCK.
- QoS/SMPS helpers set WME, UAPSD, APSD, MIMO PS, and rate-cap flags.

`ath11k_peer_assoc_prepare()` resets the WMI argument and calls all helpers, then caches peer NSS into `ath11k_sta`. STA-mode BSS association (`ath11k_bss_assoc()`) finds the AP station, prepares peer assoc, recalculates HE TXBF, sends peer assoc, waits for confirmation, sets SMPS, brings the vdev up, handles deferred authorization, sends OBSS PD and DTIM policy, and stops 11d scans. BSS disassociation downs the vdev, clears rekey data, and cancels connection-loss work.

AP/mesh station association helpers in this chunk (`ath11k_station_assoc()` and `ath11k_station_disassoc()`) send peer assoc, wait for completion, set fixed peer rates if a single HT/VHT/HE rate is selected, configure SMPS, update legacy station counts and RTS/CTS protection, configure UAPSD AP power-save, and clear peer keys on disassociation. The mac80211 station state callback that invokes them is outside this line range.

### BSS information changes

`ath11k_mac_op_bss_info_changed()` is the central BSS reconfiguration callback. It updates beacon interval, beacon template, BA buffer size for HE, DTIM, SSID/hidden SSID, BSSID, beacon enable/up/down, HE operation params, ERP CTS protection, slot time, preamble, association/disassociation, txpower, STA power save, multicast/broadcast rates, management/beacon basic rates, TWT enable/disable, HE OBSS PD, BSS color collision/config, FTM responder, FILS discovery or unsolicited broadcast probe response templates, and ARP offload IPv4 state. It serializes most work under `conf_mutex`.

`ath11k_mac_config_obss_pd()` translates HE spatial reuse controls into WMI PDEV params and optional SRG/non-SRG color/BSSID bitmaps, with monitor-mode disabling of OBSS PD thresholds. `ath11k_mac_fils_discovery()` retrieves mac80211 FILS or unsolicited probe-response templates and enables/disables firmware periodic transmission.

### Scan and remain-on-channel state

Scan state is kept in `ar->scan` and protected by `data_lock` for state transitions plus `conf_mutex` for WMI commands. `ath11k_mac_op_hw_scan()` optionally starts 11d-assisted host scan, moves IDLE to STARTING, fills `scan_req_params` from cfg80211 scan request SSIDs, IEs, channels, random MAC, dwell duration, PSC/RNR 6 GHz behavior, and starts WMI scan. It queues timeout work based on firmware max scan time plus margins. `ath11k_start_scan()` waits for the firmware scan-start completion and stops scan on timeout. `ath11k_scan_stop()` sends scan cancel, waits for completion, and force-cleans scan state if firmware does not deliver completion. `ath11k_scan_abort()` moves RUNNING to ABORTING and delegates to stop. `__ath11k_mac_scan_finish()` reports scan completion or ROC expiry to mac80211, clears state, cancels timeout, and completes waiters.

`ath11k_mac_op_cancel_remain_on_channel()` clears `roc_notify`, aborts scan, unlocks, and cancels scan timeout work. The visible part of `ath11k_mac_op_remain_on_channel()` starts by taking `conf_mutex`, taking `data_lock`, and moving IDLE scan state to STARTING while reinitializing `started`, `completed`, and `on_channel` completions. The rest is beyond line 9718.

### Key installation and security state

`ath11k_install_key()` maps mac80211 ciphers to WMI ciphers, sets management IV generation flags for CCMP/GCMP, handles raw-mode IV/tailroom flags, sends `ath11k_wmi_vdev_install_key()`, and waits for `install_key_done`. BIP ciphers and globally disabled hardware crypto fall back to software.

`ath11k_mac_op_set_key()` validates key index, finds the peer under `base_lock`, flushes peer fragments on SET_KEY, chooses pairwise/group flags, and handles a firmware GTK rekey race by suppressing group-key clear while AP stations exist. It installs/removes keys when allowed, configures DP PN replay detection, updates peer key slots, unicast/multicast key indices, encryption types, and station PN type.

`ath11k_clear_peer_keys()` and `ath11k_set_group_keys()` clear all stored peer keys or reinstall group keys. The latter is used by later station-add logic outside this chunk when `reinstall_group_keys` is set.

`ath11k_mac_op_set_rekey_data()` stores GTK rekey KCK, KEK, and replay counter in `arvif->rekey_data` and enables offload. The debug dump for `"kek"` uses `rekey_data->kck` as the buffer, which is suspicious and may be a copy/paste bug; see risks.

### Rate control and bitrate masks

Per-peer rate updates are split between immediate state capture and worker execution. `ath11k_mac_op_sta_rc_update()` checks that the peer exists, records changed bandwidth/NSS/SMPS fields under `data_lock`, and queues `ath11k_sta_rc_update_wk()`. The worker clamps NSS to configured masks, updates WMI peer bandwidth/phymode in different orders for upgrades vs downgrades, updates NSS and SMPS, and for supported-rate changes either sets a peer fixed HT/VHT/HE rate or clears fixed rate and sends a peer assoc update.

`ath11k_mac_op_set_bitrate_mask()` validates single legacy rate, single NSS masks, VHT/HE fixed-rate compatibility, and range-shaped VHT/HE MCS maps. It stores the vif bitrate mask, iterates stations to disable fixed peer rates or queue supported-rate updates, and sends vdev-level rate params through `ath11k_mac_set_rate_params()`. HE GI/LTF handling uses separate fixed-rate and autorate WMI params; non-HE uses fixed rate, NSS, LDPC, and SGI params.

### TX path and management-over-WMI

`ath11k_mac_op_tx()` stores vif/cipher metadata in `ATH11K_SKB_CB`, diverts non-hardware-encap management frames to `ath11k_mac_mgmt_tx()`, and sends data through `ath11k_dp_tx()`. The management path bounds the WMI queue, prioritizes non-probe-response management frames by dropping probe responses when pending count is high, increments `num_pending_mgmt_tx`, and queues auxiliary work.

`ath11k_mgmt_over_wmi_tx_work()` validates the skb vif and allocated vdev, optionally fills action-frame measurement power fields, sends through `ath11k_mac_mgmt_tx_wmi()`, or drops/free-completes on failure. `ath11k_mac_mgmt_tx_wmi()` allocates a management buffer id, optionally appends MIC tailroom for protected action/deauth/disassoc frames, DMA maps the skb, handles CFR unassociated probe response metadata, and sends WMI management TX. Completion/free paths remove idr entries, DMA unmap, free the skb through mac80211, decrement pending count, and wake `txmgmt_empty_waitq`.

`ath11k_mac_drain_tx()`, `ath11k_mac_flush_tx_complete()`, `ath11k_mac_wait_tx_complete()`, and `ath11k_mac_op_flush()` coordinate data and management TX drain/wait using `synchronize_net()`, work cancellation, queue purge, `dp.tx_empty_waitq`, and `txmgmt_empty_waitq`.

### Capabilities, antennas, and regulatory/TPC

HT/VHT/HE capability setup derives mac80211 bands from firmware pdev caps and configured chain masks. `ath11k_create_ht_cap()` and `ath11k_create_vht_cap()` build supported HT/VHT structures, adjust STBC/TXBF for chain counts, and fill MCS maps. `ath11k_mac_copy_he_cap()` builds per-iftype HE capabilities for station/AP/mesh, filters unsupported mesh HE features, adjusts TWT and 1024-QAM bits by role, generates PPET, and sets 6 GHz capability values. `__ath11k_set_antenna()` updates WMI TX/RX chain masks when the radio is on/restarted and reloads HT/VHT/HE caps.

6 GHz TPC support includes helpers for number of power levels, start frequency, segment center frequency, PSD/EIRP channel power lookup, TPE parsing, and `ath11k_mac_fill_reg_tpc_info()`. That function combines AP TPE, local regulatory channel power, PSD vs non-PSD mode, local power constraint, firmware max allowed power, idle-PS behavior, and AP power type into `arvif->reg_tpc_info`, later sent by vdev start or regulatory handling.

`ath11k_mac_op_set_bios_sar_specs()` validates cfg80211 SAR specs, checks firmware/hardware BIOS SAR support, sets the BIOS geo table, builds a fixed-size two-chain SAR table from sub-spec frequency indices, and sends it to firmware.

### Statistics and offload helpers

`ath11k_mac_fw_stats_request()` resets cached stats, sends a WMI stats request, and waits for both first stats and done completions. `ath11k_mac_handle_get_txpower()` uses PDEV firmware stats to report current txpower, falling back to vif txpower when stats are unavailable or CAC is running.

`ath11k_mac_op_get_survey()` maps a flat channel index across 2/5/6 GHz bands, optionally requests BSS channel survey from firmware for the active channel, copies cached survey data, and marks in-use channel. `ath11k_mac_op_sta_statistics()` reports RX/TX duration, cached TX rate, chain RSSI from PPDU or firmware stats, combined/beacon signal with optional dB-to-dBm conversion, and EWMA signal average.

`ath11k_mac_op_ipv6_changed()` collects link-local/global unicast and anycast IPv6 addresses from `inet6_dev`, records address type and vif MAC into `arp_ns_offload`, and derives solicited-node multicast addresses for firmware NS offload.

## State And Synchronization

- `ar->conf_mutex` serializes most mac80211 callbacks and WMI operations that mutate vdev/radio state.
- `ar->data_lock` protects scan state, firmware statistics lists/counters, station rate-control update fields, survey copies, channel queues, and `rx_channel`.
- `ab->base_lock` protects peer lookup/list state and some regulatory/DFS fields.
- `ab->tbl_mtx_lock` is paired with `base_lock` for peer hash/list cleanup.
- `ar->txmgmt_idr_lock` protects `txmgmt_idr`; per-DP TX rings have `tx_idr_lock`.
- RCU is used for active pdev pointers, vif chanctx access, interface iteration, station lookup, and IPv6 anycast traversal.
- Completions include `vdev_setup_done`, `vdev_delete_done`, `peer_assoc_done`, `install_key_done`, `scan.started`, `scan.completed`, `scan.on_channel`, `fw_stats_complete`, `fw_stats_done`, `bss_survey_done`, `completed_11d_scan`, and reset/reconfigure completions in `ath11k_base`.
- Bit flags include monitor flags, CAC running, crash flush, raw mode, hardware crypto disabled, 11d service support, firmware service capabilities, and dev/radio reset state.
- Counters and maps include `free_vdev_map`, `allocated_vdev_map`, `num_created_vdevs`, `num_started_vdevs`, `num_peers`, `num_stations`, per-vif `num_stations`, per-vif `num_legacy_stations`, `num_pending_mgmt_tx`, and `dp.num_tx_pending`.

## Dependencies

This chunk is a bridge across several subsystems:

- Linux wireless APIs: mac80211 (`ieee80211_*`), cfg80211 (`cfg80211_*`, channel definitions, BSS/TPE/SAR structures), nl80211 enums, station/vif/channel contexts, scan and remain-on-channel flows.
- Kernel primitives: RCU, mutexes, spinlocks, completions, wait queues, workqueues, delayed work, timers, idr, DMA mapping, sk_buff manipulation, list operations, bit operations, endian helpers, and IPv6 address structures.
- ath11k local modules: WMI command/event contracts from `wmi.h`; datapath TX/RX from `dp_tx.h` and `dp_rx.h`; peer table and lifecycle from `peer.h`; regulatory handling from `core.h`/reg code; hardware params from `hw.h`; debug logging/debugfs from `debug.h` and `debugfs_sta.h`; CFR helpers; spectral/testmode/WoW hooks.
- Firmware service bits drive many branches: MBSSID param location, 11d offload/host-scan integration, 6 GHz current-country extension/TPC, SRG spatial reuse, spoof MAC, RTT/FTM responder, BSS channel info, BIOS SAR, RSSI stats, dB-to-dBm conversion, idle power save, raw/native/Ethernet encapsulation, and hardware MAC sequencing.

## Risks And Edge Cases

- The chunk frequently mutates firmware state after partial local state updates. Error paths usually log and return, but local flags/counters can already be changed; examples include monitor start after vdev start, add-interface after list insertion, and channel-switch restart failures.
- Several firmware waits have fixed timeouts. Missed firmware events force local cleanup for scans but may leave firmware state ambiguous for vdev setup/delete, peer assoc, key install, stats, and survey.
- `ath11k_mac_setup_nontx_vif_params()` parses nested MBSSID profiles with direct pointer arithmetic and limited structural validation; malformed or unexpected beacon profiles could risk incorrect RSN inheritance or bounds assumptions.
- `ath11k_mac_set_key()` intentionally suppresses group-key deletion while AP stations exist to avoid a firmware rekey race. That workaround depends on later first-station-add reinstall behavior outside this chunk.
- `ath11k_peer_assoc_h_vht()` modifies the local `vht_mcs_mask` pointer from `arvif->bitrate_mask` when the user-selected NSS exceeds the peer NSS. That is stateful and may affect future peers/rate decisions.
- `ath11k_mac_set_hemcsmap()` uses `cap->tx_chain_mask_shift` for the RX chainmask shift expression; this may be intentional due to firmware layout, but it looks suspicious because HT/VHT setup uses `rx_chain_mask_shift`.
- `ath11k_mac_op_set_rekey_data()` debug-dumps the KEK label using `rekey_data->kck` instead of `rekey_data->kek`, likely a diagnostic copy/paste error.
- `ath11k_mac_op_bss_info_changed()` sends many WMI commands independently and does not roll back earlier BSS changes when later updates fail.
- Scan and ROC share `ar->scan` state. ROC cancellation and HW scan cancellation both use scan abort logic, so ordering with firmware scan events and delayed timeout work is sensitive.
- Management TX pending accounting depends on every WMI completion/error path eventually calling the free/drop path. Queue purge handles queued SKBs, but in-flight WMI buffers rely on completion or explicit idr cleanup.
- `ath11k_mac_config_mon_status_default()` loops over RXDMA rings and returns only the final `ret`, so earlier ring setup failures could be overwritten by later success.
- 6 GHz TPC calculations dereference channels returned by `ieee80211_get_channel()` without local null checks in the helper functions, relying on valid regulatory channel tables for derived center frequencies.
- Fragmentation threshold deliberately returns unsupported because firmware clears "more fragments"; callers must not expect software fragmentation fallback.

## Unresolved Cross-Chunk References

- The requested line range ends inside `ath11k_mac_op_remain_on_channel()`. The allocation of `scan_req_params`, WMI scan setup, wait for `scan.on_channel`, timeout scheduling, cleanup, and return behavior are outside this chunk.
- The mac80211 `ath11k_ops` table is outside this chunk, so callback wiring and conditional WoW/debugfs/testmode entries must be verified in the following chunk.
- Station add/remove/state transition callbacks that allocate `ath11k_sta`, create/delete peers, invoke `ath11k_station_assoc()`/`ath11k_station_disassoc()`, and trigger group-key reinstall are outside this range.
- Late channel/rate setup, interface combinations, hardware registration/unregistration, MAC address setup, and allocation/destruction functions are outside this chunk.
- Many WMI completions and event handlers that set `last_wmi_vdev_start_status`, complete vdev/key/peer/scan/stats/survey waiters, update `ar->scan.state`, populate firmware stats, and free management TX ids are implemented outside this chunk.
- Peer lifecycle internals (`ath11k_peer_create()`, `ath11k_peer_delete()`, `ath11k_peer_cleanup()`, peer hash helpers), DP TX/RX behavior, PN replay configuration, CFR pool handling, spectral stop, regulatory channel-list handling, and WoW callbacks are external dependencies that need separate research.


### chunk_a9fdade163bb_0002 lines 9719-10896

# Chunk Research: chunk_a9fdade163bb_0002

Source path: `sources/linux/drivers/net/wireless/ath/ath11k/mac.c`
Line range: 9719-10896

## Scope Notes

This chunk starts in the middle of `ath11k_mac_op_remain_on_channel()` and continues through the end of `mac.c`. It covers remain-on-channel scan completion handling, station add/remove/state transitions, the `ieee80211_ops` table, channel/rate and interface-combination setup, MAC registration/unregistration/allocation/destruction, and STA keepalive setup.

## APIs and Entry Points

- `ath11k_mac_op_remain_on_channel()` tail, visible from line 9719: configures scan state as ROC, allocates a one-channel WMI scan request, starts the scan, waits for `ar->scan.on_channel`, and schedules `ar->scan.timeout`.
- `ath11k_mac_station_add()` initializes per-station driver state and creates firmware/data-path peer resources for a new mac80211 station.
- `ath11k_mac_station_remove()` tears down vdev-delay state, data-path peer resources, firmware peer state, station counts, and station stats allocations.
- `ath11k_mac_op_sta_state()` is the mac80211 station-state callback wired into `ath11k_ops.sta_state`; it translates mac80211 state transitions into ath11k peer create/delete, association, authorization, regulatory, and disassociation work.
- `ath11k_ops` is the exported callback table passed to `ieee80211_alloc_hw()`, binding mac80211 operations to ath11k implementations.
- `ath11k_mac_update_ch_list()` disables channels outside firmware/regulatory low/high frequency windows.
- `ath11k_get_phy_id()` maps WMI 2 GHz or 5 GHz capability flags to per-band PHY IDs from `pdev->cap`.
- `ath11k_mac_setup_channels_rates()` allocates and publishes 2 GHz, 5 GHz, and 6 GHz supported-band tables on `wiphy`.
- `ath11k_mac_setup_mac_address_list()` publishes a multi-address list for dual-station devices.
- `ath11k_mac_setup_iface_combinations()` allocates and publishes cfg80211 interface-combination limits.
- `__ath11k_mac_unregister()` and `ath11k_mac_unregister()` unregister one radio or all radios and free resources allocated during registration.
- `__ath11k_mac_register()` configures the mac80211 `hw`/`wiphy`, registers it with mac80211, applies regulatory/debugfs setup, and unwinds on error.
- `ath11k_mac_register()` initializes global MAC registration state and registers every radio in `ab->pdevs`.
- `ath11k_mac_allocate()` allocates `ieee80211_hw` instances, initializes each `struct ath11k`, attaches WMI pdev state, and initializes locks, completions, work items, queues, monitor state, and firmware stats.
- `ath11k_mac_destroy()` frees allocated `ieee80211_hw` instances and firmware stats.
- `ath11k_mac_vif_set_keepalive()` sends WMI STA keepalive settings for STA vdevs when firmware advertises support.

## Control Flow

The remain-on-channel tail uses `ar->conf_mutex` for high-level serialization and `ar->data_lock` around scan state. If the scan state was set to `ATH11K_SCAN_STARTING`, it builds a passive one-channel scan request with `ATH11K_SCAN_ID`, dwell/max scan times derived from twice `max_remain_on_channel_duration`, optional probe-request filtering on multi-pdev hardware, and `burst_duration = duration`. It calls `ath11k_start_scan()`, rolls scan state back to idle on immediate failure, waits up to three seconds for the on-channel completion, stops the scan on timeout, and schedules delayed timeout work for the requested ROC duration on success.

Station addition is a staged allocation/create path under `ar->conf_mutex`: increment station accounting, optionally reinstall group keys for the first station, allocate RX stats, create the firmware peer, optionally allocate extended TX stats, set mesh 4-address peer capability, set up data-path peer state, optionally start a delayed vdev for non-AP vdevs, and initialize average RSSI. Each failure label unwinds only the resources acquired so far.

Station removal reverses the main peer setup path: optional early vdev stop for delayed non-AP vdevs, DP peer cleanup, firmware peer delete, station-accounting decrement, and TX/RX stats frees. Unlike add, it returns early if early vdev stop fails, leaving later peer cleanup for a subsequent caller or recovery path.

`ath11k_mac_op_sta_state()` dispatches on mac80211 station transitions:

- `NOTEXIST -> NONE`: zero and initialize `ath11k_sta`, attach it to `arvif`, initialize station work items, and call station add.
- `NONE -> NOTEXIST`: cancel station work before locking, remove station, then defensively search the peer table and manually delete a stale peer entry if the normal delete path left one behind; it also decrements CFR peer tracking.
- `AUTH -> ASSOC` for AP, mesh, or adhoc: call `ath11k_station_assoc()` and update current/previous bandwidth under `data_lock`.
- `ASSOC -> AUTHORIZED`: mark peer authorized under `base_lock`; for STA vdevs that are up, send `WMI_PEER_AUTHORIZE`; for 6 GHz STA operation with channel-context and CC extension support, update the regulatory channel list using the AP power type from `vif->bss_conf`.
- `AUTHORIZED -> ASSOC`: mark peer unauthorized.
- `ASSOC -> AUTH` for AP, mesh, or adhoc: call `ath11k_station_disassoc()`.

The registration path is layered. `ath11k_mac_allocate()` creates `ieee80211_hw` objects using `ath11k_ops` and initializes per-radio software state. `ath11k_mac_register()` initializes shared peer hash state, assigns MAC addresses, initializes TX management IDR state, and calls `__ath11k_mac_register()` for each radio. `__ath11k_mac_register()` updates pdev capabilities, sets supported bands, HT/VHT/HE capabilities, interface combinations, hardware flags, wiphy features, queue sizes, data-size hooks, cipher suites, extended capabilities, regulatory state, SAR support, and finally calls `ieee80211_register_hw()`. After registration it masks monitor mode if unsupported, applies regulatory updates, optionally applies a current country code, and registers debugfs.

Unregistration calls `ieee80211_unregister_hw()`, frees pending management TX IDs, destroys the IDR, frees allocated band channel arrays, interface combinations, interface limits, and address arrays, and clears the device pointer. Destroy frees firmware stats and the `ieee80211_hw` allocation for each radio.

## State and Data Mutations

- Scan state fields touched here: `ar->scan.is_roc`, `vdev_id`, `roc_freq`, `roc_notify`, `state`, completions, and delayed timeout work.
- Station state: `arvif->num_stations`, `arvif->reinstall_group_keys`, `arsta->rx_stats`, `arsta->tx_stats`, `arsta->avg_rssi`, `arsta->arvif`, `arsta->peer_ps_state`, `arsta->bw`, `arsta->bw_prev`, and station work items.
- Peer state: firmware peers are created/deleted through ath11k peer APIs; peer authorization is mirrored in `peer->is_authorized`; stale peer cleanup mutates the peer rhash/list and `ar->num_peers`.
- Registration state: `ar->mac.sbands[*]`, `ar->supports_6ghz`, `ar->hw->wiphy` bands/features/flags/cipher suites/interface combinations/addresses/SAR capabilities, `ar->max_num_stations`, `ar->max_num_peers`, `ab->cc_freq_hz`, and `ab->free_vdev_map`.
- Allocation state: per-radio `pdev->ar`, `ar->hw`, `ar->ab`, `ar->pdev`, `ar->pdev_idx`, `ar->lmac_id`, WMI pointer, chain masks/counts, locks, completions, work items, queues, monitor flags, 11d scan state, and firmware stats.

## Dependencies

This chunk depends heavily on Linux mac80211/cfg80211 APIs: `struct ieee80211_ops`, `ieee80211_alloc_hw()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, `ieee80211_hw_set()`, `wiphy_ext_feature_set()`, `wiphy_read_of_freq_limits()`, station state enums, interface type enums, channel definitions, and wiphy feature/flag constants.

It also depends on ath11k subsystems defined elsewhere:

- WMI scan, peer, keepalive, service-bit, capability, and regulatory helpers such as `ath11k_wmi_start_scan_init()`, `ath11k_start_scan()`, `ath11k_scan_stop()`, `ath11k_wmi_set_peer_param()`, `ath11k_wmi_sta_keepalive()`, and `ath11k_wmi_supports_6ghz_cc_ext()`.
- Peer table helpers such as `ath11k_peer_create()`, `ath11k_peer_delete()`, `ath11k_peer_find()`, `ath11k_peer_rhash_delete()`, `ath11k_peer_rhash_tbl_init()`, and `ath11k_peer_rhash_tbl_destroy()`.
- Data-path setup/cleanup helpers `ath11k_dp_peer_setup()` and `ath11k_dp_peer_cleanup()`.
- Capability, channel, rate, and hardware-parameter data such as `ath11k_2ghz_channels`, `ath11k_5ghz_channels`, `ath11k_6ghz_channels`, `ath11k_g_rates`, `ath11k_a_rates`, `TARGET_NUM_STATIONS()`, `TARGET_NUM_PEERS_PDEV()`, and `TARGET_NUM_VDEVS()`.
- Regulatory and power helpers such as `ath11k_reg_init()`, `ath11k_regd_update()`, `ath11k_reg_set_cc()`, and `ath11k_reg_handle_chan_list()`.
- Optional subsystems gated by config or service bits: WoW, debugfs, testmode, IPv6 address changes, BIOS SAR, NLO scheduled scan, RTT/FTM responder, BSS color offload, multi-BSSID, CFR, and mesh.

## Error Handling and Cleanup

The chunk uses kernel-style `goto` unwinds for allocation and registration failures. Station-add unwind paths free TX/RX stats, delete the firmware peer, and decrement station accounting as appropriate. Channel/rate setup frees previously allocated lower-band channel arrays when a later band allocation fails. Registration unwind frees interface combinations and channels and clears the `ieee80211` device pointer; if registration already succeeded, it unregisters the hardware before freeing local allocations.

The radio-level register loop cleans up only radios that successfully completed `__ath11k_mac_register()` and destroys the shared peer rhash table on failure. The allocation loop calls `ath11k_mac_destroy()` on failure, which frees all already assigned `pdev->ar` instances.

## Risks and Edge Cases

- The chunk begins after the `ATH11K_SCAN_IDLE` case setup started, so the full remain-on-channel function signature and all entry checks are outside this line range. The visible code assumes the scan state machine and completions were initialized before the excerpt.
- `ath11k_mac_station_remove()` returns immediately when `ath11k_mac_stop_vdev_early()` fails, so peer cleanup, station count decrement, and stats freeing are skipped on that error path.
- `ath11k_mac_op_sta_state()` manually frees a stale peer after `ath11k_mac_station_remove()` under both `tbl_mtx_lock` and `base_lock`; correctness depends on peer table/list ownership rules outside this chunk.
- `ath11k_mac_setup_iface_combinations()` makes both interface-combination entries share the same `limits` array. This is intentional for cleanup, which frees only `iface_combinations[0].limits`, but it means any later mutation of limits affects both combinations.
- `ath11k_mac_setup_channels_rates()` can set `ar->supports_6ghz = true`; no reset is visible on partial failure or repeated setup, so caller lifecycle assumptions matter.
- The registration path calls `ieee80211_register_hw()` before masking monitor mode when monitor support is absent; the in-code comment acknowledges a short race where monitor mode is temporarily exposed.
- `ath11k_mac_setup_mac_address_list()` silently ignores allocation failure, leaving `wiphy->addresses` unset even when dual-station support exists.
- `ath11k_mac_register()` increments `ar->mac_addr[4]` by radio index when using a base MAC address; carry/overflow handling is not visible here.
- `ath11k_mac_allocate()` contains a FIXME about calling `ath11k_wmi_pdev_attach()` for `wmi[0]` even though it may already be initialized during attach.

## Unresolved Cross-Chunk References

- The beginning of `ath11k_mac_op_remain_on_channel()` and the implementation of `ath11k_mac_op_cancel_remain_on_channel()` are outside this chunk; they are needed to fully validate ROC state transitions and cancellation behavior.
- Definitions of `struct ath11k`, `struct ath11k_base`, `struct ath11k_vif`, `struct ath11k_sta`, peer structures, hardware parameters, and scan state enums are outside this chunk.
- Many callbacks assigned in `ath11k_ops` are implemented earlier in `mac.c` or other files and are not researched here.
- Helper functions for station association/disassociation, key reinstall, delayed vdev start/stop, CFR tracking, WMI commands, DP peer setup, regulatory updates, WoW, debugfs, firmware stats, and peer hash management are referenced but not defined in this chunk.
- Since this chunk ends at EOF, there are no later same-file references after line 10896, but externally visible functions here are used by the ath11k core attach/detach lifecycle outside this file.

