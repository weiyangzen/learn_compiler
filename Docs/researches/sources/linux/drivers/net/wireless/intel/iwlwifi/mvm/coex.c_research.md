# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/coex.c

## Purpose
This file implements Bluetooth/Wi-Fi coexistence policy for MVM devices. It initializes firmware coexistence mode, processes BT coexistence notifications, selects primary/secondary 2.4 GHz channel interference masks, adjusts SMPS and reduced TX power, reports RSSI-driven changes, and answers rate/TX policy questions for aggregation, MIMO, antenna availability, TPC, single-antenna selection, and TX priority.

## Important APIs/Data Structures
- `iwl_ci_mask` maps 2.4 GHz channel and bandwidth placement to coexistence interference masks.
- `iwl_mvm_send_bt_init_conf()` sends `BT_CONFIG` according to force-antenna mode, MPLUT support, and enabled modules.
- `struct iwl_bt_iterator_data` carries the latest BT notification and selected primary/secondary channel contexts through interface iteration.
- `iwl_mvm_rx_bt_coex_old_notif()` stores `mvm->last_bt_notif` and triggers policy recomputation.
- `iwl_mvm_bt_notif_per_link()` applies per-link SMPS, primary/secondary channel selection, reduced TX power, and RSSI-event thresholds.
- Public policy helpers include `iwl_mvm_coex_agg_time_limit()`, `iwl_mvm_bt_coex_is_mimo_allowed()`, `iwl_mvm_bt_coex_is_ant_avail()`, `iwl_mvm_bt_coex_is_shared_ant_avail()`, `iwl_mvm_bt_coex_is_tpc_allowed()`, `iwl_mvm_bt_coex_get_single_ant_msk()`, and `iwl_mvm_bt_coex_tx_prio()`.

## Control Flow
Initialization sends a BT coexistence configuration, clearing cached notification and channel-interference command state. When a BT notification arrives, the driver logs it, copies it into `mvm->last_bt_notif`, and iterates active station/AP interfaces. Per link, non-2.4 GHz contexts relax constraints; 2.4 GHz station links update SMPS according to BT activity, RRC status, association state, and schema version. AP and station links participate in primary/secondary channel-context selection; low-latency links are kept primary and TCM load can periodically swap primary/secondary if the secondary has more load.

After iteration, pre-AX210 devices build a `BT_COEX_CI` command using the channel masks for selected primary/secondary 2.4 GHz channel contexts. The command is sent only if it differs from `mvm->last_bt_ci_cmd`. RSSI events later enable or disable reduced TX power unless force mode, no-BT, invalid station, or loose coexistence policy prevents it.

## Dependencies
- mac80211 VIF/link/channel-context state and active interface iteration.
- Firmware API types and commands from `fw/api/coex.h`: `BT_CONFIG`, `BT_COEX_CI`, `BT_COEX_UPDATE_REDUCED_TXP`, LUT types, and notification fields.
- Runtime MVM state: `last_bt_notif`, `last_bt_ci_cmd`, `bt_force_ant_mode`, TCM load, VIF low-latency flags, PHY context IDs, station IDs, and config antenna masks.
- Constants from `constants.h`, especially reduced TX power thresholds and feature toggles.

## Integration Points
- Rate control and aggregation ask this file whether to limit aggregation time or MIMO.
- TX path asks `iwl_mvm_bt_coex_tx_prio()` for coexistence priority on 2.4 GHz frames.
- Power/save and association code observe SMPS and reduced-TX-power effects.
- VIF/channel changes call `iwl_mvm_bt_coex_vif_change()` to recompute coexistence state without waiting for a new BT notification.

## Risks
- Some decisions are explicitly racy when called from TX/rate-control paths without `mvm->mutex`; the intended consequence is short-lived policy inaccuracy.
- The channel mask table is indexed by hardware channel value and assumes valid 2.4 GHz channel contexts.
- Force-antenna mode bypasses normal notification handling; tests need to cover both normal and forced modes.
- Reduced TX power is skipped on AX210 and newer but applied asynchronously on older families, so behavior is device-family dependent.
- Multi-link support is partial and relies on default-link PHY context in some public helpers.

## Test/Build Signals
- Build signal comes from `coex.o` in `iwlmvm-y`.
- Runtime signals include `IWL_DEBUG_COEX()` notification logs, `BT_COEX_CI` send failures, and reduced TX power command errors.
- Useful tests include no BT, low/high BT traffic, loose/tight/TX-disallowed LUTs, 2.4 GHz plus 5/6 GHz VIFs, low-latency VIF primary selection, AP plus STA coexistence, RSSI high/low events, force antenna modes, and device-family split before/after AX210.
