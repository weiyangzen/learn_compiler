# Research: sources/linux/net/mac80211/uhr.c

## Purpose

`uhr.c` contains UHR capability handling for mac80211. Its current role is narrow: convert a parsed UHR capability information element into the per-link station capability structure stored on `link_sta_info`, while respecting whether the local interface type and supported band advertise UHR support.

## Important APIs and Data Structures

- `ieee80211_uhr_cap_ie_to_sta_uhr_cap()` is the only function in the file.
- Inputs are `struct ieee80211_sub_if_data *sdata`, `struct ieee80211_supported_band *sband`, `const struct ieee80211_uhr_cap *uhr_cap`, `u8 uhr_cap_len`, and `struct link_sta_info *link_sta`.
- Output state is `struct ieee80211_sta_uhr_cap *sta_uhr_cap = &link_sta->pub->uhr_cap`.
- The function stores `has_uhr`, copies `uhr_cap->mac`, and copies PHY capability data returned by `ieee80211_uhr_phy_cap(uhr_cap, from_ap)`.
- The `uhr_cap_len` parameter is present but unused in this implementation.

## Control Flow

The function first clears the destination `sta_uhr_cap` with `memset()`, ensuring stale station UHR state is removed even when no usable capability is present. It then checks `ieee80211_get_uhr_iftype_cap_vif(sband, &sdata->vif)`. If local band/interface capabilities do not support UHR for this vif, it returns with an all-zero destination.

When local support exists, the function marks `sta_uhr_cap->has_uhr = true`, copies the MAC capability field from the incoming UHR IE, determines whether the peer capability should be interpreted as coming from an AP by checking `sdata->vif.type == NL80211_IFTYPE_STATION`, and copies the PHY capability block selected by `ieee80211_uhr_phy_cap(uhr_cap, from_ap)`.

## Dependencies

- Includes only `ieee80211_i.h`, relying on mac80211 internal definitions for sub-interface, station link, UHR capability layouts, and helper declarations.
- Depends on cfg80211/mac80211 interface type constants, specifically `NL80211_IFTYPE_STATION`.
- Depends on UHR parser/helper functions or macros exposed through internal headers: `ieee80211_get_uhr_iftype_cap_vif()` and `ieee80211_uhr_phy_cap()`.
- Uses standard kernel `memset()`.

## Integration Points

- This function is intended for station/link capability population during association or peer capability parsing. It updates `link_sta->pub->uhr_cap`, which is the public station capability data visible to the rest of mac80211 and drivers.
- The supported-band/interface-type gate ties peer UHR acceptance to local advertised hardware and vif capabilities.
- The `from_ap` decision integrates station-mode parsing with different PHY capability layout or interpretation rules for AP-originated UHR capability IEs.

## Risks

- `uhr_cap_len` is not validated here. The caller must ensure `uhr_cap` points to a sufficiently long parsed UHR capability element before this helper dereferences MAC and PHY fields.
- The destination is cleared before local support is checked, so callers should not invoke this as a speculative merge unless replacing previous UHR state is intended.
- A null `sdata`, `sband`, `uhr_cap`, `link_sta`, or `link_sta->pub` would crash; the helper assumes validated mac80211 parser inputs.
- Since PHY extraction depends on `from_ap`, incorrect interface type or use outside the expected association direction could copy the wrong PHY capability variant.

## Test and Build Signals

- Build coverage requires UHR-related definitions in `ieee80211_i.h` and associated wireless headers to be enabled and consistent with this helper.
- Useful runtime checks are association or peer parsing tests where local band/vif does and does not advertise UHR support, confirming `has_uhr` and MAC/PHY capability fields are populated or cleared as expected.
- Negative parser tests should cover truncated UHR capability IEs at the caller boundary, since this file does not enforce `uhr_cap_len`.
- There are no local self-tests in this file; confidence comes from mac80211 capability parsing tests, driver association smoke tests with UHR-capable peers, and kernel build warnings for the currently unused `uhr_cap_len` parameter.
