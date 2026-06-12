# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/tdls.c

## Purpose
`tdls.c` implements TDLS peer tracking and TDLS channel-switch support for iwlwifi MVM. It keeps firmware informed about TDLS peers, protects TDLS discovery, handles firmware channel-switch notifications, sends TDLS channel-switch commands, retries periodic switches, and cancels TDLS channel switching safely.

## Important APIs/data structures
- Public APIs include `iwl_mvm_teardown_tdls_peers()`, `iwl_mvm_tdls_sta_count()`, `iwl_mvm_recalc_tdls_state()`, `iwl_mvm_mac_mgd_protect_tdls_discover()`, `iwl_mvm_rx_tdls_notif()`, `iwl_mvm_tdls_ch_switch_work()`, `iwl_mvm_tdls_cancel_channel_switch()`, `iwl_mvm_tdls_channel_switch()`, and `iwl_mvm_tdls_recv_channel_switch()`.
- Static helpers include `iwl_mvm_tdls_config()`, `iwl_mvm_tdls_update_cs_state()`, `iwl_mvm_tdls_check_action()`, and `iwl_mvm_tdls_config_channel_switch()`.
- Key state lives in `mvm->tdls_cs`, including current state, current station ID, delayed work, remembered peer station ID, channel definition, initiator flag, operation class, switch-timing IE offset, sent timestamp, and a copied template SKB.
- Firmware command structures used here include `iwl_tdls_config_cmd` and `iwl_tdls_channel_switch_cmd`.

## Control flow
- Peer tracking iterates `mvm->fw_id_to_mac_id` under `mvm->mutex`, filters TDLS stations, optionally filters by VIF, and either counts peers or requests mac80211 teardown.
- Recalculation sends a power update when the first TDLS peer appears or the last disappears, and sends TDLS_CONFIG_CMD when firmware advertises TDLS channel-switch capability.
- TDLS discovery protection uses either session protection or legacy time events for roughly two DTIM intervals so setup responses can be received on channel.
- Channel-switch command preparation validates the action against the local TDLS switch state machine, locates the peer station, chooses the target channel or base channel, fills timing and frame template data, configures encryption/rate metadata, sends TDLS_CHANNEL_SWITCH_CMD, and updates local state.
- Firmware TDLS notifications mark switch success/failure, move to ACTIVE on successful off-channel operation, and schedule delayed work after a DTIM interval.
- The delayed work returns to IDLE, resends a channel-switch request to the remembered peer if still valid, and schedules the next retry interval.
- Cancel flow validates the active peer, clears saved peer state and SKB, optionally sleeps one DTIM to let the PHY return to the base channel, and flushes delayed work.

## Dependencies
- Depends on mac80211 TDLS station flags, TDLS action parameters, VIF beacon/DTIM data, SKB template handling, and `ieee80211_tdls_oper_request()`.
- Depends on MVM station mapping and TX command helpers from station/TX code.
- Uses time-event/session-protection helpers for TDLS discovery.
- Uses firmware capability `IWL_UCODE_TLV_CAPA_TDLS_CHANNEL_SWITCH` and firmware TDLS command/notification formats.
- Uses workqueues, mutex locking, RCU-protected station lookups, and firmware debug logging.

## Integration points
- Integrated with station add/remove through TDLS peer recalculation and TDLS switch cleanup expectations.
- Integrated with mac80211 managed-mode TDLS discovery and TDLS channel-switch callbacks.
- Firmware notifications enter through `iwl_mvm_rx_tdls_notif()`.
- Uses `sta.c` queue/TX command helpers to build the channel-switch frame payload sent by firmware.
- Uses `time-event.c` session protection APIs to keep the device on channel during discovery.

## Risks
- Only one TDLS channel-switch peer is supported; attempts to switch with another peer return busy and require correct cleanup.
- The state machine rejects stale, out-of-order, or conflicting request/response/move actions. Mistakes can leave peers stuck off-channel or retrying too aggressively.
- The code stores a copied SKB template for retries; cancel and error paths must free it exactly once.
- DTIM-derived delays assume valid beacon configuration and are used for both retry timing and PHY return waits.
- Channel selection falls back to saved peer channel or current base channel depending on state; missing channel context causes warning/error behavior.

## Test/build signals
- Build coverage requires TDLS firmware command structures, mac80211 TDLS callback types, and MVM TX helper declarations.
- Runtime signals include TDLS debug state transitions, firmware command return values, firmware TDLS notification status, and delayed-work retry behavior.
- Functional validation should cover peer add/remove, first/last peer power updates, outgoing switch, incoming request/response handling, cancellation, and stale response rejection.
