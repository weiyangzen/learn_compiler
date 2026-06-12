# Research: sources/linux/drivers/staging/rtl8723bs/os_dep/wifi_regd.c

## Purpose
`wifi_regd.c` implements rtl8723bs custom regulatory-domain setup for cfg80211. It installs a world-style 2.4 GHz regulatory domain, then overlays the driver's channel plan onto the registered `wiphy` by disabling all channels and re-enabling only those present in `mlmeextpriv.channel_set`.

## Important APIs/Data Structures
- `RTW_2GHZ_CH01_11` describes active-scan channels 1 through 11.
- `RTW_2GHZ_CH12_13` describes channels 12 and 13 with passive/no-IR scan restrictions.
- `rtw_regdom_rd` is a custom `struct ieee80211_regdomain` with alpha2 `"99"` and two regulatory rules.
- `_rtw_reg_apply_flags()` maps the driver's channel plan to cfg80211 channel flags.
- `_rtw_reg_notifier_apply()` handles regulatory notifications by reapplying hard-coded flags.
- `_rtw_regdomain_select()` returns the custom regulatory domain.
- `_rtw_regd_init_wiphy()` configures regulatory fields on a `wiphy`.
- `rtw_regd_init()` and `rtw_reg_notifier()` are the externally used init/notifier entry points.

## Control Flow
Initialization sets `wiphy->reg_notifier`, marks the wiphy as using custom regulatory data, relaxes strict regulatory/beacon-hint flags, applies `rtw_regdom_rd` with `wiphy_apply_custom_regulatory()`, and then calls `_rtw_reg_apply_flags()`. Applying flags first disables every channel on every supported band, then iterates the driver's channel set. For each channel, it converts channel number to frequency, finds the cfg80211 channel, and sets no flags for active scan or `IEEE80211_CHAN_NO_IR` for passive scan.

## Dependencies
The file depends on `drv_types.h`, `rtw_wifi_regd.h`, cfg80211 regulatory structures, `wiphy_to_adapter()`, `struct mlme_ext_priv`, `struct rt_channel_info`, `SCAN_PASSIVE`, `NUM_NL80211_BANDS`, and `rtw_ieee80211_channel_to_frequency()` from the cfg80211 integration file.

## Integration Points
`ioctl_cfg80211.c` calls `rtw_regd_init(wiphy, rtw_reg_notifier)` while allocating the wireless device. The driver's MLME extension channel plan determines which cfg80211 channels remain usable. Subsequent regulatory requests call `rtw_reg_notifier()`, which reapplies the same channel-plan flags.

## Risks
- Regulatory handling is mostly hard-coded and ignores the details of `struct regulatory_request`.
- Channels outside the 2.4 GHz mapping return frequency zero and therefore are not enabled.
- The code disables all bands before applying the Realtek channel plan; an incomplete channel set can hide otherwise valid channels.
- The passive-scan comment uses older terminology, while the code writes `IEEE80211_CHAN_NO_IR`.

## Test/Build Signals
- Build coverage should catch cfg80211 regulatory flag/name changes.
- Runtime checks should inspect `iw phy` output for channel 1-11 active availability and passive/no-IR behavior for channel-plan passive entries.
- Tests should vary `mlmeextpriv.channel_set` and confirm disabled channels remain unavailable.
- Regulatory notification tests should verify reapplication after country changes does not enable channels outside the driver plan.
