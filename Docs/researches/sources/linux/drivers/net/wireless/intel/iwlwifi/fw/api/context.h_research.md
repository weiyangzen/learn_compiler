# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/context.h

## Purpose

This header defines common firmware context ID/color encoding and context actions used by PHY, MAC, binding, and related context commands.

## Important APIs/data structures

- `enum iwl_ctxt_id_and_color` defines bit positions, masks, invalid values, and color encoding.
- `FW_CMD_ID_AND_COLOR()` packs a context ID and color into the firmware dword format.
- `enum iwl_ctxt_action` defines invalid, add, modify, and remove operations.
- `IWL_LMAC_24G_INDEX` and `IWL_LMAC_5G_INDEX` name common LMAC indexes.

## Control flow

Callers create a context dword with `FW_CMD_ID_AND_COLOR()`, choose an action, and send the result in MAC, PHY, binding, key, or queue commands. Firmware uses the color field to reject stale context references on APIs that support colored contexts.

## Dependencies

The header is self-contained apart from common kernel integer definitions supplied by includers. Other firmware API headers depend on its constants in comments and payload fields.

## Integration points

Binding commands, PHY contexts, MAC contexts, scheduler queues, and security key commands use these action and identity conventions. It is a small shared ABI layer across multiple command groups.

## Risks

Wrong context colors can cause valid-looking commands to target stale or removed contexts. Newer firmware may rely on `FW_CTXT_ID_INVALID` rather than full ID/color invalid encoding, so call sites must follow the firmware family contract.

## Test/build signals

Build signals are successful inclusion by command payload definitions. Runtime signals include accepted add/modify/remove context commands and no firmware rejections due to invalid ID/color fields during vif churn.
