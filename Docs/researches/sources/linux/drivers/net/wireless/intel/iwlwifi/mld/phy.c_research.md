# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/phy.c

## Purpose
This file manages MLD PHY context allocation and firmware configuration. It translates mac80211 channel context definitions into iwlwifi firmware PHY context commands and sends global PHY configuration.

## Important APIs/Data Structures
- `iwl_mld_allocate_fw_phy_id()` allocates the next free firmware PHY context id from `mld->used_phy_ids`.
- `iwl_mld_get_chandef_from_chanctx()` chooses `ctx->def` or `ctx->min_def` depending on AP FTM/FILS usage.
- `iwl_mld_get_fw_ctrl_pos()` converts cfg80211 control-channel offset to firmware control-position encoding.
- `iwl_mld_phy_fw_action()` sends `PHY_CONTEXT_CMD` ADD/MODIFY/REMOVE style actions.
- `iwl_mld_send_phy_cfg_cmd()` sends global `PHY_CONFIGURATION_CMD`.
- `iwl_mld_update_phy_chandef()` refreshes cached chandef and modifies the firmware context.

## Control Flow
PHY id allocation scans clear bits and marks the selected id used. For channel contexts, the file iterates active interfaces to detect AP usages that require the full channel definition rather than minimum definition. Firmware context commands are then populated with id/color, action, puncturing, channel, band, width, control position, and optional AP SBB fields before being sent.

## Dependencies
The file depends on mac80211 channel context structures, `struct iwl_mld_phy` from `phy.h`, command helpers from `hcmd.h`, firmware PHY context definitions, firmware calibration data, and MLD antenna/capability helpers.

## Integration Points
Interface/channel-context management calls these helpers when channel contexts are allocated or modified. MLO channel-load decisions read `struct iwl_mld_phy` state populated alongside these PHY contexts.

## Risks
Channel-width and control-position encodings must match firmware expectations exactly. `iwl_mld_get_chandef_from_chanctx()` depends on active-interface iteration and may choose a broader chandef for AP features, affecting firmware resource use. PHY id exhaustion returns `-ENOSPC` and must be handled by callers.

## Test/Build Signals
`iwl_mld_allocate_fw_phy_id()` is KUnit-exported. Runtime `WARN()` calls flag invalid channel widths, and command send failures emit firmware command errors.
