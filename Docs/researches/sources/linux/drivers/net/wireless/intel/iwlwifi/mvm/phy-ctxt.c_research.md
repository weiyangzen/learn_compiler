# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/phy-ctxt.c

## Purpose
This file manages firmware PHY contexts for MVM channel configuration. It translates cfg80211 channel definitions into firmware channel and control-position fields, builds PHY context commands, sends RLC receive-chain configuration when required, and maintains PHY context reference counts.

## Important APIs/Data Structures
Public entry points are `iwl_mvm_get_channel_width`, `iwl_mvm_get_ctrl_pos`, `iwl_mvm_phy_send_rlc`, `iwl_mvm_phy_ctxt_add`, `iwl_mvm_phy_ctxt_ref`, `iwl_mvm_phy_ctxt_changed`, `iwl_mvm_phy_ctxt_unref`, and `iwl_mvm_phy_ctx_count`.

Key data structures include `struct iwl_mvm_phy_ctxt`, `struct cfg80211_chan_def`, `struct iwl_phy_context_cmd`, `struct iwl_phy_context_cmd_v1`, `struct iwl_phy_context_cmd_tail`, and `struct iwl_rlc_config_cmd`. Important command fields are `id_and_color`, `action`, channel info, LMAC ID, RX chain info, and TX chain info.

## Control Flow
Width and control-position helpers map cfg80211 channel definitions to firmware constants. PHY command construction first fills the context ID/color and action, then fills channel info and either legacy tail fields or modern command fields based on `PHY_CONTEXT_CMD` version. RX chain selection chooses valid antennas, idle chain count, active MIMO chain count, and optionally expands single-stream operation to two chains when RX diversity is allowed.

`iwl_mvm_phy_ctxt_add` records the channel, width, and center frequency, sends an ADD command, then increments the context reference count. `iwl_mvm_phy_ctxt_changed` requires an existing reference, sends only RLC updates if the channel definition did not materially change and RLC command version is new enough, otherwise sends MODIFY. If binding CDB support is present and the band changes, it removes and re-adds the context. `iwl_mvm_phy_ctxt_unref` decrements the reference count and sends REMOVE when the last user drops it.

`iwl_mvm_phy_send_rlc` sends `RLC_CONFIG_CMD` version 2 when RLC is not firmware-offloaded and not disabled for the context. `iwl_mvm_phy_ctx_count` iterates active station and AP interfaces, counts distinct bound PHY context IDs, and returns the bit count.

## Dependencies
The file depends on mac80211/cfg80211 channel definitions and interface iteration, firmware command APIs and versions, MVM antenna helpers, `iwl_mvm_set_chan_info_chandef` from the header, RX diversity policy, RLC offload capability checks, lockdep assertions on `mvm->mutex`, and firmware context action constants.

## Integration Points
mac80211 channel-context callbacks and MVM binding code use these functions when interfaces acquire, change, or release channel contexts. `quota.c` relies on the current PHY context IDs and colors to allocate time quotas. `power.c` and other per-vif logic use the same `deflink.phy_ctxt` pointers to reason about channel sharing. Firmware command layout helpers in `mvm.h` are used here for channel-info tail and padding.

## Risks
Reference counting is central: calling `ref` before `add`, missing `unref`, or removing while users remain will desynchronize firmware and driver state. Command version checks control layout size and whether RX chain data belongs in the PHY context command or an RLC command. Channel band changes under CDB require remove/add rather than modify. The `ap` channel-definition parameters are currently unused, which can hide assumptions if future code expects AP-specific behavior. The remove path ignores the return value from `iwl_mvm_phy_ctxt_apply`.

## Test/Build Signals
Tests should cover 20/40/80/160/320 MHz width mapping, control-position encoding above and below center, ADD/MODIFY/REMOVE sequencing, RLC command sending and offloaded no-op behavior, band-change remove/add with CDB binding support, reference-count transitions, RX diversity chain selection, debugfs RX chain override, and active PHY context counting across station and AP interfaces.
