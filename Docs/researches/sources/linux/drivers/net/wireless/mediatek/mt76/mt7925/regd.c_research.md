# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/regd.c

## Purpose
This file implements MT7925 regulatory-domain support around CLC firmware data, ACPI country policy, 11be/EHT enablement, channel disabling, and regulatory notifier handling.

## Important APIs/Data Structures
Important APIs are `mt7925_regd_clc_supported()`, `mt7925_regd_be_ctrl()`, `mt7925_mcu_regd_update()`, `mt7925_regd_notifier()`, `mt7925_regd_change()`, and `mt7925_regd_init()`. It consumes MT7925 CLC tables, `mt792x_phy.clc`, `mt792x_phy.clc_chan_conf`, `dev->has_eht`, `dev->regd_change`, `dev->regd_user`, and ACPI MTCL configuration.

## Control Flow
CLC is disabled by module parameter or USB transport. `mt7925_regd_be_ctrl()` checks ACPI MTCL and CLC BE-control rules to decide whether EHT remains enabled, then refreshes HE/EHT capabilities when the state changes. Channel update walks 2 GHz, 5 GHz, and 6 GHz supported-band channels, marking EHT unavailable or disabling UNII ranges when CLC/ACPI policy disallows them. `mt7925_mcu_regd_update()` serializes with the mt76 mutex, sends CLC to firmware, updates BE/channel state, sets channel domain, reapplies SAR power, clears progress flags, and wakes waiters. The notifier records user/world/country changes and either updates immediately or defers until resume.

## Dependencies
It depends on cfg80211 regulatory APIs, mac80211 wiphy bands, MT7925 MCU regulatory commands, MT792x ACPI SAR helpers, SAR transmit power setup, and shared mt792x mutex/PM state.

## Integration Points
PCI resume waits for `regd_in_progress` and calls `mt7925_mcu_regd_update()` for deferred changes. mac80211/cfg80211 call the notifier. Firmware CLC state and host channel flags are kept in sync here.

## Risks
Regulatory mistakes can expose disabled channels or incorrectly suppress EHT. The code intentionally ignores repeated or world-domain changes after boot, so alpha2 state must be managed carefully. USB currently reports no CLC support.

## Test/Build Signals
Build requires regulatory and ACPI helper symbols. Runtime signals include valid alpha2 handling, correct `NO_EHT`/disabled channel flags after country changes, SAR reapplication, and no suspend/resume wait timeout on `regd_in_progress`.
