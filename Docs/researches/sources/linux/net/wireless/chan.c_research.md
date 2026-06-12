# Research: sources/linux/net/wireless/chan.c

## Purpose
Implements cfg80211 channel definition creation, validation, compatibility checks, DFS/CAC state helpers, regulatory beacon permission checks, and channel usability queries.

## Important APIs/Data Structures
Major exported APIs include `cfg80211_chandef_create()`, `nl80211_chan_width_to_mhz()`, `cfg80211_chandef_valid()`, `cfg80211_chandef_primary()`, `cfg80211_chandef_compatible()`, `cfg80211_chandef_dfs_required()`, `cfg80211_chandef_dfs_usable()`, `cfg80211_chandef_dfs_cac_time()`, `cfg80211_chandef_usable()`, `cfg80211_reg_check_beaconing()`, `cfg80211_any_usable_channels()`, and `wdev_chandef()`. Important structures are `struct cfg80211_chan_def`, `struct ieee80211_channel`, `struct wiphy`, and per-band capability structures.

## Control Flow
Channel definitions are created from channel type, then validated for control frequency placement, S1G/EDMG rules, 6 GHz center alignment, 80+80 separation, channel 14 limitations, and puncturing bitmap legality. Usability checks combine channel flags, HT/VHT/EHT/EDMG/S1G capabilities, prohibited flags, and permitting flags. DFS helpers iterate subchannels to set DFS state, set CAC state, determine DFS requirement, determine CAC time, and check availability. Beacon permission first ensures basic usability, handles DFS availability, applies NO_IR relaxation rules, and then evaluates final prohibited/permitted flags.

## Dependencies
Depends on cfg80211 core state, regulatory helpers, nl80211 enums, ieee80211 band/channel helpers, bitfield utilities, and driver ops for monitor channel setting. It assumes wiphy locking for checks that inspect active interfaces.

## Integration Points
Used by AP, mesh, IBSS, radar, regulatory, monitor, and nl80211 paths to validate requested channels. `wdev_chandef()` exposes the active channel definition for beaconing interface types. DFS state changes feed regulatory propagation and radar event handling in `mlme.c`.

## Risks
Regulatory/channel policy is dense and band-specific; mistakes can create illegal operation or reject valid channels. Puncturing validation must preserve primary channel availability. NO_IR and DFS relaxation depend on current interface state and feature flags, so lock coverage is important. Some restrictions are noted as TODO for complex 80/160/80+80 driver-specific limits.

## Test/Build Signals
Builds into `cfg80211.o`. Strong tests include chandef validation for all widths, 6 GHz center frequencies, S1G/EDMG, puncturing bitmaps, DFS usable/required states, CAC timing, NO_IR relaxation, monitor-only channel setting, and `CFG80211_REG_RELAX_NO_IR` on/off builds.
