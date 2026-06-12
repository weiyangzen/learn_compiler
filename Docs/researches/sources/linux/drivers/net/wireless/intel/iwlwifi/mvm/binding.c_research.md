# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/binding.c

## Purpose
This file manages firmware binding contexts that associate one PHY context with one or more MAC/VIF contexts. It adds, modifies, or removes binding firmware state when VIFs attach to or detach from a PHY context, and provides LMAC selection for CDB-capable devices.

## Important APIs/Data Structures
- `struct iwl_mvm_iface_iterator_data` collects VIF MAC IDs/colors sharing a PHY context, tracks an ignored VIF, and stores the target `struct iwl_mvm_phy_ctxt`.
- `iwl_mvm_binding_cmd()` builds and sends `struct iwl_binding_cmd` to `BINDING_CONTEXT_CMD`.
- `iwl_mvm_binding_add_vif()` and `iwl_mvm_binding_remove_vif()` are the external add/remove APIs.
- `iwl_mvm_binding_update()` chooses add/modify/remove action based on other active interfaces using the same PHY.
- `iwl_mvm_get_lmac_id()` maps band and CDB capability to `IWL_LMAC_24G_INDEX` or `IWL_LMAC_5G_INDEX`.

## Control Flow
Add/remove starts from a VIF and its default-link PHY context. The file iterates active interfaces, ignoring the VIF currently being updated, and collects MAC IDs/colors for interfaces already bound to the same PHY context. If no other interface remains, add becomes `FW_CTXT_ACTION_ADD` and remove becomes `FW_CTXT_ACTION_REMOVE`; otherwise the action remains `FW_CTXT_ACTION_MODIFY`. On add, the current VIF is appended to the collected MAC list. The final firmware command contains the binding ID/color, PHY ID/color, optional LMAC ID, and up to `MAX_MACS_IN_BINDING` MAC entries.

## Dependencies
- Requires `mvm->mutex` for `iwl_mvm_binding_update()`.
- Uses mac80211 active interface iteration.
- Uses firmware capability checks for `IWL_UCODE_TLV_CAPA_BINDING_CDB_SUPPORT` and `IWL_UCODE_TLV_CAPA_CDB_SUPPORT`.
- Calls `iwl_mvm_sf_update()` before adding and after successful removal to coordinate spatial-frequency behavior.
- Uses firmware command helpers `iwl_mvm_send_cmd_pdu_status()` and context ID/color encoding macros.

## Integration Points
- PHY context management calls binding add/remove as MACs join or leave channels.
- MAC context management supplies VIF IDs/colors through `struct iwl_mvm_vif`.
- Quota, power, and SF logic rely on correct binding state before multiple MACs share a PHY.
- CDB devices use `iwl_mvm_get_lmac_id()` to select the LMAC that owns the binding.

## Risks
- Binding arrays are capped by `MAX_MACS_IN_BINDING`; overflowing the collection returns or warns.
- Add path fails if SF cannot be disabled when required, because firmware forbids some SF states with many bound MACs.
- Firmware status is separate from transport command return; both must be checked.
- The file assumes default-link PHY context usage and is not a full per-link binding implementation.

## Test/Build Signals
- Build signal comes from `binding.o` in `iwlmvm-y`.
- Runtime signals include `IWL_ERR()` messages for send failures, firmware status failures, and SF update failures.
- Useful scenarios are single VIF add/remove, multiple VIFs sharing a PHY, CDB-capable devices on 2.4/5 GHz, and removal where the binding transitions from modify to remove.
