# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/rxmq.c

## Purpose

`rxmq.c` implements the Intel iwlwifi MVM multi-queue receive path. It consumes firmware RX notifications and MPDU descriptors, builds `sk_buff` instances, fills `ieee80211_rx_status`, handles decrypt/checksum metadata, performs PN and duplicate validation, manages A-MPDU reorder buffers, and finally passes accepted frames to mac80211 through `ieee80211_rx_napi()`. It also handles monitor-mode no-data notifications, frame-release notifications, RX queue sync notifications, and beacon-filter average-energy notifications.

## Important APIs/Data Structures

- Entry points in this file include `iwl_mvm_rx_mpdu_mq()`, `iwl_mvm_rx_monitor_no_data()`, `iwl_mvm_rx_queue_notif()`, `iwl_mvm_rx_frame_release()`, `iwl_mvm_rx_bar_frame_release()`, and `iwl_mvm_rx_beacon_filter_notif()`.
- `struct iwl_mvm_rx_phy_data` is the local normalized PHY metadata carrier. It hides descriptor-version differences by storing rate flags, channel, energy, GP2 timestamp, HE/EHT PHY data words, TSF-overload state, and no-data RX vectors.
- `struct iwl_rx_mpdu_desc` is the firmware MPDU descriptor parsed from `rxb_addr(rxb)->data`; newer AX210+ devices use the `v3` descriptor fields while older devices use `v1`.
- `struct ieee80211_rx_status` is populated in the SKB control block and carries mac80211-visible information such as band, frequency, signal, encoding, NSS, bandwidth, GI/LTF, checksum, decrypt flags, radiotap flags, timestamps, and A-MPDU metadata.
- Reordering relies on `struct iwl_mvm_baid_data`, `struct iwl_mvm_reorder_buffer`, and `struct iwl_mvm_reorder_buf_entry`, looked up through `mvm->baid_map[baid]`.
- Duplicate and PN tracking use per-station MVM state: `struct iwl_mvm_sta`, `struct iwl_mvm_rxq_dup_data`, and `struct iwl_mvm_key_pn`.

## Control Flow

The main data path starts in `iwl_mvm_rx_mpdu_mq()`. It rejects RX while hardware restart is active, validates descriptor length, normalizes rate/channel/timestamp/energy fields into `iwl_mvm_rx_phy_data`, allocates a small SKB head, marks CRC/FIFO failures for monitor visibility, derives band and TSF timestamps, then finds the station either by firmware station ID or source address. It calls `iwl_mvm_rx_crypto()` before building the final SKB payload so bad MIC, invalid ICV, unknown encrypted aggregation, or protected beacon replay failures can be dropped early.

After crypto validation, `iwl_mvm_rx_fill_status()` decodes rate flags into mac80211 status fields. It sets bandwidth, encoding, rate index, NSS, STBC, LDPC, short-GI, signal chains, frequency, device timestamp, PTP-adjusted monitor timestamp when enabled, HE radiotap data via `iwl_mvm_rx_he()`, EHT TLVs via `iwl_mvm_rx_eht()`, and L-SIG metadata via `iwl_mvm_decode_lsig()`. HE/EHT helpers translate firmware PHY words and RX vectors into radiotap HE, HE-MU, EHT, and EHT-USIG fields, including RU allocation and 320 MHz handling.

When a station is known, the function updates traffic-monitor scheduling, channel-switch TX-unblock state, RSSI accounting, debug triggers, checksum offload status, duplicate detection, A-MSDU QoS/address fixes for older hardware, and aggregation last-RX timing. Default queue management frames additionally update scheduled-scan pass-all state and set boot-time timestamps.

`iwl_mvm_create_skb()` then copies the 802.11 header plus selected head data into the SKB and attaches the rest of the RX page as an RX fragment. It accounts for firmware padding, crypto IV length, MIC/FCS stripping, and checksum-complete SNAP-header correction. The final SKB is either buffered by `iwl_mvm_reorder()`, consumed by time-sync/MEI scan filters, or passed to mac80211 through `iwl_mvm_pass_packet_to_mac80211()`, which performs final PN validation before `ieee80211_rx_napi()`.

Reorder release is driven both inline and by notifications. `iwl_mvm_reorder()` validates BAID/TID/station mapping, drops old or duplicate sequence numbers, queues frames by sequence number, and releases up to the firmware-provided NSSN when safe. `iwl_mvm_rx_frame_release()` and `iwl_mvm_rx_bar_frame_release()` call `iwl_mvm_release_frames_from_notif()` to flush buffered frames. `iwl_mvm_rx_queue_notif()` handles internal RX queue sync messages and DELBA cleanup by releasing all frames in the relevant queue reorder buffer.

`iwl_mvm_rx_monitor_no_data()` is a monitor-mode path for zero-length PSDU/no-data notifications. It builds an SKB with `RX_FLAG_NO_PSDU`, decodes no-data PHY vectors, fills radiotap/mac80211 RX status, overrides NSS from RX vector fields where needed, marks the MAC header after radiotap data, and injects it through mac80211.

## Dependencies

The file includes Linux Ethernet/SKB helpers and local iwlwifi headers: `iwl-trans.h`, `mvm.h`, `fw-api.h`, and `time-sync.h`. It depends heavily on mac80211 and cfg80211 APIs such as `ieee80211_rx_napi()`, `ieee80211_find_sta_by_ifaddr()`, `ieee80211_iterate_stations_atomic()`, `ieee80211_key_mic_failure()`, `ieee80211_key_replay()`, `cfg80211_rx_unprot_mlme_mgmt()`, and radiotap status definitions. Firmware-facing dependencies include RX descriptor bitfields, rate flags, BAID maps, notification formats, capability checks, and transport RX buffer helpers such as `rxb_addr()`, `rxb_offset()`, and `rxb_steal_page()`.

## Integration Points

- mac80211 receives accepted frames through `ieee80211_rx_napi()` or `ieee80211_rx_irqsafe()` in related scan-filter flows outside this file.
- MVM station and VIF state are consulted for PN tracking, duplicate tracking, checksum feature flags, AP beacon-protection keys, CSA TX blocking, RSSI updates, and average beacon energy.
- Firmware debug runtime integrates through RSSI triggers and `iwl_fw_dbg_collect_trig()`.
- Time synchronization and MEI filtering are late-stage consumers that can intercept SKBs before mac80211.
- The scan subsystem observes beacon/probe-response traffic via `mvm->sched_scan_pass_all`, and beacon filter notifications update the average energy later used by RX signal reporting.

## Risks

- Descriptor-version branching is hardware-family sensitive; mixing `v1`, `v3`, and no-data version assumptions can corrupt timestamps, rate flags, or energy reporting.
- RX SKB construction is fragile because header length, crypto IV length, firmware padding, MIC/FCS stripping, and RX page offsets must stay consistent.
- PN and duplicate validation are queue-specific. Incorrect queue, station, TID, or A-MSDU subframe handling can cause replay acceptance or valid-frame drops.
- Reorder state is shared across RX queues and protected by per-buffer locks plus RCU lookups. BAID/TID/station mismatches or stale notifications can otherwise release or drop the wrong traffic.
- HE/EHT radiotap decoding contains many bitfield translations and compile-time equivalence checks. New firmware metadata formats or 802.11 amendments can silently make reported monitor data incomplete or misleading.
- Monitor-mode paths intentionally preserve failed CRC/PLCP frames; downstream code must honor the failure flags.

## Test/Build Signals

- Compile coverage should include both older pre-AX210 descriptor layouts and AX210+ `v3` layouts, plus firmware command/notification versions that enable EHT and no-data notification version 3.
- Runtime signals include absence of `WARN_ON_ONCE()` from BAID, station ID, queue sync cookie, and frame-release validation paths.
- RX functional tests should cover encrypted unicast, multicast before GTK install, protected beacons, A-MSDU deaggregation, A-MPDU reorder release, BAR release, monitor no-data frames, and checksum offload.
- Useful observable behavior includes successful traffic delivery through mac80211, no stuck reorder buffers after DELBA/release notifications, correct scan pass-all beacon/probe-response detection, and stable RSSI/radiotap reporting in monitor mode.
