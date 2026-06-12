# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/sf.c

## Purpose

`sf.c` manages Smart FIFO state for Intel iwlwifi MVM. Smart FIFO is configured according to the active interface topology and station association state so firmware can use different receive buffering/watermark behavior for uninitialized, init-off, and full-on states.

## Important APIs/Data Structures

- The public entry point is `iwl_mvm_sf_update(struct iwl_mvm *mvm, struct ieee80211_vif *changed_vif, bool remove_vif)`.
- `struct iwl_mvm_active_iface_iterator_data` carries interface-iteration state: VIF to ignore, AP station for a station VIF, station-derived Smart FIFO state, and active MAC count.
- `iwl_mvm_bound_iface_iterator()` counts bound non-P2P interfaces and records station association state and AP station pointer.
- `sf_full_timeout_def` and `sf_full_timeout` are static timeout tables indexed by `SF_NUM_SCENARIO` and `SF_NUM_TIMEOUT_TYPES`; they provide default/unassociated and single-BSS associated full-on timeout profiles.
- `iwl_mvm_fill_sf_command()` builds `struct iwl_sf_cfg_cmd`, including state, watermarks, long-delay timeouts, and full-on timeout tables.
- `iwl_mvm_sf_config()` validates state transitions and sends `REPLY_SF_CFG_CMD` asynchronously.

## Control Flow

`iwl_mvm_sf_update()` first exits early when firmware advertises `IWL_UCODE_TLV_API_SMART_FIFO_OFFLOAD`, when hardware restart is in progress, or when the changed VIF is a P2P device. It then iterates active interfaces atomically, ignoring the VIF being removed/changed, and counts bound non-P2P MACs. If a changed VIF is being added or updated rather than removed, it increments the active count for that VIF.

The active count drives state selection. With no active MACs, the new state is `SF_INIT_OFF`. With one active MAC, a remaining/removing flow reuses the station state captured during iteration. Otherwise, if the changed VIF is not a station, Smart FIFO is set to `SF_UNINIT`; if it is an associated station with a DTIM period, the AP station is used and the state becomes `SF_FULL_ON`; otherwise the state is `SF_INIT_OFF`. With multiple active MACs, Smart FIFO is disabled/uninitialized through `SF_UNINIT`.

`iwl_mvm_sf_config()` skips redundant non-`SF_FULL_ON` transitions, validates the requested state, fills the command, sends it asynchronously with `iwl_mvm_send_cmd_pdu()`, and updates `mvm->sf_state` only on successful send. It deliberately allows repeated `SF_FULL_ON` configuration because association-time antenna/NSS capability changes can require new watermarks without a state change.

`iwl_mvm_fill_sf_command()` chooses watermarks. The scan long-delay watermark is always `SF_W_MARK_SCAN`. If an AP station is supplied, it walks all station links under RCU, detects whether HT/VHT/HE/EHT capabilities are present, and finds maximum RX NSS. Non-legacy stations select SISO, MIMO2, or MIMO3 watermarks based on max NSS; legacy stations use the legacy watermark. Without a station, it defaults to a MIMO2 watermark. It fills long-delay timeouts with `SF_LONG_DELAY_AGING_TIMER` and copies associated or default full-on timeout tables depending on whether a station was supplied.

## Dependencies

This file includes only `mvm.h`, and all meaningful dependencies are local driver/mac80211 symbols surfaced through that header. It uses mac80211 interface iteration, station/link capability structures, VIF association and DTIM fields, RCU dereference helpers, firmware capability checks, MVM VIF conversion, MVM status bits, Smart FIFO constants, and the MVM firmware command sender.

## Integration Points

- Interface lifecycle and association code call `iwl_mvm_sf_update()` when VIF topology or association state changes.
- mac80211 active interface iteration supplies current VIF topology and station association state.
- Firmware receives `REPLY_SF_CFG_CMD` with the chosen Smart FIFO state and timeout/watermark table.
- Station link capabilities influence watermarks in multi-link scenarios because `iwl_mvm_fill_sf_command()` scans `sta->link[]`.
- Driver state `mvm->sf_state` suppresses redundant commands while still permitting full-on reconfiguration.

## Risks

- Active-interface counting must match interface add/remove timing. A wrong `changed_vif` or `remove_vif` value can select the wrong Smart FIFO state.
- The single-active-MAC case depends on station metadata captured during iteration; non-station or missing AP-station cases intentionally avoid `SF_FULL_ON`.
- `SF_FULL_ON` requires a station pointer. If association state and `mvmvif->ap_sta` are inconsistent, the command is rejected with `-EINVAL`.
- Watermark selection depends on per-link NSS/capability data under RCU. Missing link data falls back toward legacy/default behavior.
- Firmware with Smart FIFO offload bypasses this entire host-managed path, so tests must distinguish offload-capable and non-offload firmware.

## Test/Build Signals

- Build signals are mostly compile-time: `BUILD_BUG_ON()` verifies timeout table dimensions against Smart FIFO command expectations.
- Runtime tests should cover no active interfaces, adding/removing one station VIF, associated station with DTIM, one non-station VIF, multiple active VIFs, P2P-device ignored paths, hardware-restart early exit, and firmware offload early exit.
- Association tests should verify that NSS/capability changes while staying in `SF_FULL_ON` still resend configuration.
- Useful instrumentation includes successful `REPLY_SF_CFG_CMD` sends, expected `mvm->sf_state` transitions, and absence of invalid-state or missing-station warnings.
