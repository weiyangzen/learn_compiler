# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tx.h

## Purpose
This header declares the MLD TX interface shared by the MLD datapath and surrounding driver code. It defines the per-mac80211-TXQ private state, invalid queue sentinels, inline helpers, and public functions implemented by the MLD TX code.

## Important APIs/Data Structures
- `IWL_MLD_INVALID_QUEUE` and `IWL_MLD_INVALID_DROP_TX` are sentinel queue IDs for hard invalid routing and intentional drops.
- `struct iwl_mld_txq` is stored in `ieee80211_txq::drv_priv` and carries firmware queue ID, allocation/full-stop status bits, a pending-add list node, and a `tx_request` atomic used to serialize TXQ draining.
- `zeroed_on_hw_restart` groups fields that should be cleared during restart handling while preserving fields outside the group.
- `iwl_mld_init_txq()` initializes the pending list and request counter.
- `iwl_mld_txq_from_mac80211()` casts mac80211 TXQ private storage into MLD queue state.
- Exported functions cover TXQ addition/removal, TXQ draining, SKB TX, response/BA handling, station queue flush/update, antenna toggling, and lowest-rate lookup.

## Control Flow
Callers initialize TXQ private storage with `iwl_mld_init_txq()`, then use `iwl_mld_ensure_queue()` or the pending-add work path to allocate a firmware queue before transmitting. The TX path drains frames with `iwl_mld_tx_from_txq()` or sends a single SKB through `iwl_mld_tx_skb()`. Firmware notifications are routed back through `iwl_mld_handle_tx_resp_notif()` and `iwl_mld_handle_compressed_ba_notif()` to reclaim transport resources and report status to mac80211.

## Dependencies
- Includes `mld.h`, so the declarations depend on core MLD types such as `struct iwl_mld`.
- Uses mac80211 structures (`struct ieee80211_txq`, `struct ieee80211_sta`, `struct ieee80211_tx_info`, `struct ieee80211_vif`) and networking `struct sk_buff`.
- Firmware responses use `struct iwl_rx_packet`.
- The status layout assumes mac80211 provides enough driver private storage for `struct iwl_mld_txq`.

## Integration Points
- TXQ private state is tied directly to mac80211 queue allocation.
- Work scheduling integrates through `iwl_mld_add_txqs_wk(struct wiphy *, struct wiphy_work *)`.
- Station lifecycle and MLO link updates use `iwl_mld_flush_link_sta_txqs()` and `iwl_mld_update_sta_txqs()`.
- Rate selection code outside this file can call `iwl_mld_get_lowest_rate()` and antenna-selection code can call `iwl_mld_toggle_tx_ant()`.

## Risks
- The `drv_priv` cast has no runtime type checking; mac80211 private allocation size must match this structure.
- Restart cleanup depends on the `zeroed_on_hw_restart` grouping remaining accurate.
- The `tx_request` protocol is subtle and must remain consistent with the implementation in `tx.c`.
- Sentinel queue IDs must never collide with real transport queue IDs.

## Test/Build Signals
- Compile-time signal is inclusion from MLD TX and station/interface code without incomplete type errors.
- Runtime validation comes from queue allocation/removal paths using initialized list heads and atomics correctly.
- Restart testing should confirm fields in `zeroed_on_hw_restart` are reset while persistent fields remain intact.
