# Research: sources/linux/drivers/net/wireless/ath/ath12k/reg.c

## Purpose

This file implements ath12k regulatory-domain handling. It receives firmware regulatory channel/rule information, builds cfg80211 regdomains, installs self-managed wiphy regulatory data, handles user country hints, updates firmware scan channel lists, maintains per-band supported frequency ranges, and frees regulatory state.

## Important APIs/Data Structures

- `ath12k_reg_init()` marks the wiphy self-managed and installs `ath12k_reg_notifier()`.
- `ath12k_reg_handle_chan_list()` builds a new `struct ieee80211_regdomain` from `struct ath12k_reg_info` and stores or queues it depending on registration state.
- `ath12k_reg_build_regd()` converts firmware 2 GHz, 5 GHz, and optional 6 GHz rules into cfg80211 rules.
- `ath12k_regd_update()` applies stored regdomains to the wiphy and updates radio frequency ranges.
- `ath12k_reg_update_chan_list()` sends enabled channels back to firmware, immediately or via `regd_channel_update_work`.
- `ath12k_reg_validate_reg_info()` classifies firmware regulatory events as valid, dropped, or fallback.

## Control Flow

The notifier handles two classes of regulatory events. Driver-initiated updates refresh firmware channel lists for all radios when hardware is on. User hints, when dynamic hints are enabled and the country changes, send WMI current-country or init-country commands to all radios, stop 11d scans, and mark the country as user-set.

Firmware channel-list events are validated, converted by `ath12k_reg_build_regd()`, and either stored as default regdomains before MAC registration or as new regdomains after registration. Post-registration updates queue `ath12k_regd_update_work()`, which calls `ath12k_regd_update()`. Channel-list updates can be queued to wait for 11d scans and active HW scans to finish before sending `ath12k_wmi_send_scan_chan_list_cmd()`.

Regdomain construction maps firmware DFS regions and regulatory flags to nl80211 flags, adds bandwidth restriction flags, handles 6 GHz AP/client rules for the requested vdev/power type, adds PSD flags, updates per-band frequency ranges, and splits ETSI weather radar bands to set the extended CAC timeout.

## Dependencies

- cfg80211/mac80211 regulatory APIs, rtnetlink RCU access, workqueues, completions, and kernel allocation.
- ath12k core, debug, MAC helper functions, WMI country/channel-list commands, WMI regulatory enums, and radio/hardware state.
- Firmware-provided `struct ath12k_reg_info` data from WMI event parsing.

## Integration Points

- WMI regulatory events call `ath12k_reg_validate_reg_info()` and `ath12k_reg_handle_chan_list()`.
- MAC registration calls `ath12k_reg_init()` and later `ath12k_regd_update()` to install default regulatory data.
- MAC scan/11d code is coordinated through scan state, completions, and `ath12k_mac_11d_scan_stop()`.
- Firmware scan behavior is updated by sending the current enabled channel list through WMI.
- 6 GHz TPC/MAC logic relies on band frequency ranges and AP power-type conversion.

## Risks

- Regulatory data is safety-sensitive. Incorrect flag mapping can allow invalid channels, wrong DFS behavior, or wrong transmit power.
- The ETSI weather-radar split mutates `n_reg_rules` and rule indices; off-by-one mistakes can corrupt the generated regdomain.
- `ath12k_regd_update()` copies regdomains under `base_lock` then calls cfg80211 outside the lock. Lifetime and copy length must stay correct.
- Queued channel-list updates allocate variable-sized command buffers; every path must free them after WMI submission.
- User regulatory hints are gated by `CONFIG_ATH_REG_DYNAMIC_USER_REG_HINTS`; behavior differs across builds.

## Test/Build Signals

- Build signal: cfg80211 regulatory flags, WMI regulatory constants, and ath12k MAC helpers compile together.
- Boot signal: firmware default regdomain is received and installed, or world regdomain fallback is used with a warning.
- User-country signal: valid user hints trigger WMI country commands, regulatory update completion, wiphy regdomain update, and firmware channel-list refresh.
- 6 GHz signal: AP/client power type selection produces expected 6 GHz rules and PSD flags.
- DFS signal: ETSI weather-radar channels show 600-second CAC where applicable.
