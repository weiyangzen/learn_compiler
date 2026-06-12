# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/mcc.c

## Purpose
This file manages MCC/regulatory-domain synchronization between firmware and cfg80211. It sends MCC update commands, parses firmware channel-profile responses into regulatory domains, initializes regulatory state at firmware start, and handles CHUB MCC update notifications.

## Important APIs/data structures
- `iwl_mld_get_regdomain()` sends an MCC update/get command and returns a newly allocated `struct ieee80211_regdomain`.
- `iwl_mld_init_mcc()` initializes MCC during firmware startup, replaying the last regulatory domain or applying BIOS/current MCC.
- `iwl_mld_update_changed_regdomain()` refreshes the current regulatory domain and applies it if firmware reports a change.
- `iwl_mld_handle_update_mcc()` handles firmware MCC CHUB notifications.
- `struct iwl_mcc_update_resp_v8` is copied from the firmware response with variable channel count validation.

## Control flow
`iwl_mld_update_mcc()` builds `MCC_UPDATE_CMD`, requests a response SKB, validates/copies the variable-length response, logs status/source/MCC, and frees the response packet. `iwl_mld_get_regdomain()` wraps that command, computes whether the domain changed, parses channel data with `iwl_parse_nvm_mcc_info()`, stores `mld->mcc_src`, and toggles puncturing permission on applicable RF types.

Firmware start calls `iwl_mld_init_mcc()`. If a wiphy regdomain already exists, it first notifies firmware of current support, then reapplies the last alpha2/source. Otherwise, it asks firmware for current `"ZZ"` state, optionally overrides with BIOS MCC, and synchronously applies the resulting regdomain. Notification handling ignores Wi-Fi-source updates while associated, otherwise requests and applies the new domain if changed.

## Dependencies
The file depends on cfg80211/mac80211 regulatory APIs, firmware MCC command/notification formats, NVM parsing (`iwl_parse_nvm_mcc_info()`), BIOS MCC lookup, firmware debug logging, and `hcmd.h` for command transmission. It asserts the wiphy lock on public get/init paths.

## Integration points
`fw.c` calls `iwl_mld_init_mcc()` after firmware configuration. Other regulatory flows can call `iwl_mld_update_changed_regdomain()` and `iwl_mld_handle_update_mcc()` through notification dispatch. `mld.h` stores `mcc_src` and BIOS puncturing state used here.

## Risks
Firmware response length is variable and must match `n_channels`; mismatch returns `-EINVAL`. Regulatory domain ownership is manual: callers must free returned domains, and this file frees temporary response copies. Ignoring Wi-Fi-source updates while associated avoids disruptive regulatory changes but can defer updates. Puncturing flags depend on RF type, BIOS state, and MCC.

## Test/build signals
Runtime signals include successful `MCC_UPDATE_CMD` responses, valid parsed regdomains, correct application through `regulatory_set_wiphy_regd[_sync]()`, and no response-size validation failures. Tests should cover current MCC query, BIOS MCC override, replay after restart, changed/unchanged status handling, associated Wi-Fi-source notification ignore, and puncturing allow/disallow toggling.
