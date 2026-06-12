# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/mac-ctxt.c

## Purpose

This file manages legacy MVM MAC contexts and shared MAC/link helpers. It allocates MAC and TSF IDs, constructs `MAC_CONTEXT_CMD` payloads for station/AP/GO/IBSS/monitor/P2P-device interfaces, calculates firmware rates/protection/QoS fields, uploads beacon templates, and handles beacon, missed-beacon, stored-beacon, probe-response, and channel-switch notifications.

## Important APIs/Data Structures

- Public APIs include `iwl_mvm_mac_ctxt_init()`, `iwl_mvm_mac_ctxt_recalc_tsf_id()`, `iwl_mvm_mac_ctxt_add()`, `iwl_mvm_mac_ctxt_changed()`, `iwl_mvm_mac_ctxt_remove()`, `iwl_mvm_mac_ctxt_beacon_changed()`, rate/protection/QoS helpers, beacon helpers, and several RX notification handlers.
- TX FIFO mapping tables are `iwl_mvm_ac_to_tx_fifo`, `iwl_mvm_ac_to_gen2_tx_fifo`, and `iwl_mvm_ac_to_bz_tx_fifo`.
- `struct iwl_mvm_mac_iface_iterator_data`, `iwl_mvm_mac_ap_iterator_data`, and `iwl_mvm_go_iterator_data` carry iterator state for MAC/TSF allocation, AP TBTT placement, and P2P extended discovery.
- Firmware payloads include `struct iwl_mac_ctx_cmd`, `iwl_mac_data_sta`, `iwl_mac_data_ap`, beacon template command versions v6/v7/current, missed beacon notifications, stored beacon notifications, probe response data notifications, and channel switch notifications.

## Control Flow

- `iwl_mvm_mac_ctxt_init()` iterates active interfaces to find free MAC/TSF IDs, optionally shares compatible TSF IDs between AP/STA contexts, preserves IDs on resume/restart, initializes link defaults, and assigns CAB queue defaults for AP/IBSS.
- `iwl_mvm_mac_ctx_send()` dispatches add/modify commands by interface type to station, AP, GO, monitor listener, P2P device, or IBSS command builders.
- Common command setup fills ID/color, action, MAC type, TSF ID, node/BSSID addresses, basic rates, short preamble/slot, QoS, and HT/CTS protection; per-type builders then add association, DTIM/TBTT, filters, P2P NoA/CTWindow, AP beacon timing, monitor filters, or IBSS beacon template IDs.
- Beacon update flow fetches a mac80211 beacon template, chooses firmware beacon command version/capability, fills TIM/CSA/ECSA/FILS/BTWT fields and TX rate flags, sends `BEACON_TEMPLATE_CMD`, then frees the skb.
- Notification handlers process beacon TX status and CSA countdown, missed beacon thresholds and debug triggers, stored beacon re-injection to mac80211 RX, probe-response NoA/CSA data replacement, and channel switch success/error completion.

## Dependencies

- mac80211 interface, link, beacon, CSA, missed-beacon, RX, P2P NoA, and station/channel APIs.
- MVM firmware command helpers and firmware API definitions from `fw-api.h`.
- MVM helpers for link initialization, time events, station allocation, Bluetooth coexistence priority, rate conversion, MU-EDCA, sequence restore, CSA scheduling/cancel, and station TX blocking.
- Kernel RCU, CRC32, random number, skb allocation, endian, and Ethernet address utilities.

## Integration Points

- This file is the main bridge between mac80211 virtual interface state and firmware MAC-context state for non-link or legacy paths.
- `link.c` reuses its basic-rate, protection, and QoS helpers for newer `LINK_CONFIG_CMD` programming.
- AP/GO beacon template programming integrates with mac80211's `ieee80211_beacon_get_template()` and firmware offload expectations.
- CSA and missed-beacon notification handling calls back into mac80211 with `ieee80211_csa_finish()`, `ieee80211_chswitch_done()`, `ieee80211_beacon_loss()`, `ieee80211_cqm_beacon_loss_notify()`, or disconnect helpers.

## Risks

- MAC/TSF allocation must be stable across resume and hardware restart; accidental reassignment can desynchronize firmware and driver state.
- Interface-type dispatch has many special cases such as P2P STA, P2P GO, P2P device, monitor sniffer station, IBSS, and nontransmitting AP.
- Beacon command formats are capability/version-dependent; wrong command version, link ID, rate flags, or offsets can break AP/GO operation or CSA.
- Notification handlers run with mixed mutex/RCU assumptions and must validate payload length/version before dereferencing firmware data.
- Missed-beacon thresholds intentionally distinguish total missed beacons from missed-since-RX; changing this can cause premature disconnects or missed loss detection.

## Test/Build Signals

- Build signal: this file depends on broad firmware MAC/beacon notification definitions and mac80211 APIs, so compile failures often indicate ABI or API drift.
- Interface tests should cover add/change/remove for station, AP, GO, monitor, P2P device, and IBSS, including uploaded-state warnings.
- Beacon tests should validate TIM detection, CSA/ECSA offsets, FILS enablement on PSC/6 GHz wide channels, BTWT offset on newer firmware, and command-version selection.
- Notification tests should exercise short and extended beacon notifications, CSA countdown and unblock timeout, missed beacon loss thresholds, stored beacon skb creation, probe-response NoA length validation, and channel-switch error disconnects.
