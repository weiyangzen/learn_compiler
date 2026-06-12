# Research: sources/linux/drivers/net/wireless/ath/ath9k/wow.c

## Purpose
`wow.c` implements ath9k Wake-on-Wireless integration with mac80211/cfg80211. It advertises supported WoW triggers, maps configured triggers to hardware flags, installs wake patterns, transitions the device into WoW suspend, restores interrupts and driver work on resume, and configures the device as a system wake source.

## Important APIs/Data Structures
- `ath9k_wowlan_support_legacy` and `ath9k_wowlan_support` advertise magic packet, disconnect, and pattern capabilities with different pattern counts.
- `ath9k_suspend(struct ieee80211_hw *hw, struct cfg80211_wowlan *wowlan)` is the main suspend entry point.
- `ath9k_resume(struct ieee80211_hw *hw)` restores pre-suspend interrupt state and wakes hardware from WoW.
- `ath9k_set_wakeup(struct ieee80211_hw *hw, bool enabled)` updates device wakeup capability.
- `ath9k_init_wow` and `ath9k_deinit_wow` attach/detach WoW capability and initialize wakeup support.
- `ath9k_wow_add_disassoc_deauth_pattern` installs two default management-frame patterns.
- `ath9k_wow_add_pattern` installs cfg80211 user patterns starting at hardware pattern index 2.
- `ath9k_wow_map_triggers` maps cfg80211 disconnect, magic packet, and user pattern requests to `AH_WOW_*` trigger bits.

## Control Flow
Suspend deinitializes channel context, locks `sc->mutex`, rejects invalid devices, missing triggers, multivif, multi-channel, or unassociated STA state, then stops work/ANI, wakes hardware, stops BT coexistence, programs disconnect/deauth and user patterns, replaces the interrupt mask with beacon-miss/global WoW interrupts, synchronizes/kills the interrupt tasklet, enables hardware WoW, restores power state, and sets `ATH_OP_WOW_ENABLED`. Resume wakes hardware, restores the saved interrupt mask, calls `ath9k_hw_wow_wakeup`, restarts work and BT coexistence, clears the WoW flag, and restores power state.

## Dependencies
- Includes `ath9k.h`.
- Depends on cfg80211 WoW structures, mac80211 hardware state, ath9k power management, interrupt helpers, BT coexistence helpers, channel-context helpers, and hardware WoW routines.
- Uses `common->curbssid` for disconnect/deauth pattern matching.

## Integration Points
- Exposes WoW capability through `hw->wiphy->wowlan`.
- Integrates with system wakeup via `device_init_wakeup` and `device_set_wakeup_enable`.
- Coordinates with interrupt handling, ANI work, BT coexistence, and channel context management during suspend/resume.

## Risks
- WoW is limited to a single associated STA context; unsupported multivif or multi-channel cases return a positive `1`, which callers must interpret correctly.
- Pattern slots 0 and 1 are reserved for default disassoc/deauth filters, reducing user pattern capacity.
- Interrupt mask manipulation must be restored exactly on resume to avoid missed normal interrupts.
- Pattern mask construction is byte-level and easy to misalign with 802.11 management frame layout.

## Test/Build Signals
- Build coverage should include WoW-capable PCI ath9k configurations.
- Runtime validation includes advertised WoW support, successful suspend with magic packet, user pattern, and disconnect triggers, and resume with expected WoW status.
- Regression checks should include non-associated, multivif, and multi-channel rejection paths plus normal interrupt operation after resume.
