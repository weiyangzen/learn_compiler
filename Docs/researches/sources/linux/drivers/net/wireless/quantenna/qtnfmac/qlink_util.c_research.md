# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/qlink_util.c

## Purpose
`qlink_util.c` implements conversion helpers between Linux cfg80211/nl80211 representations and Quantenna QLINK wire representations. It is glue code for interface types, channel widths, channel definitions, hidden SSID settings, ACL data, band/DFS/channel flags, regulatory rules, and bitmap probing.

## Important APIs/data structures
- `qlink_iface_type_to_nl_mask()` maps a single QLINK interface type to an nl80211 interface type bitmask.
- `qlink_chan_width_mask_to_nl()` converts a QLINK channel-width capability mask to nl80211 channel-width bits.
- Static helpers `qlink_chanwidth_to_nl()` and `qlink_chanwidth_nl_to_qlink()` translate one channel-width enum value in either direction.
- `qlink_chandef_q2cfg()` and `qlink_chandef_cfg2q()` bridge `struct qlink_chandef` and `struct cfg80211_chan_def`.
- `qlink_hidden_ssid_nl2q()`, `qlink_acl_data_cfg2q()`, `qlink_utils_band_cfg2q()`, and `qlink_utils_dfs_state_cfg2q()` translate cfg80211 policy enums to QLINK enums.
- `qtnf_utils_is_bit_set()` safely probes a byte-array bitmap.
- `qlink_utils_chflags_cfg2q()` and `qlink_utils_regrule_q2nl()` translate channel/regulatory rule flags and limits.

## Control flow
Most functions are direct switch or bitmask translations. Channel definition conversion resolves a Linux channel through `ieee80211_get_channel()` when going QLINK to cfg80211, then fills width and center-frequency fields. ACL conversion copies the policy, entry count, and MAC address array. Regulatory-rule conversion copies frequency, bandwidth, antenna gain, EIRP, DFS CAC time, and remaps each QLINK regulatory flag to nl80211 flags.

## Dependencies
This file includes `<linux/nl80211.h>` and `qlink_util.h`. It depends on cfg80211/mac80211 objects (`struct wiphy`, `struct cfg80211_chan_def`, `struct cfg80211_acl_data`, `struct ieee80211_reg_rule`), endian conversion helpers, `BIT()`, and QLINK definitions from `qlink.h`.

## Integration points
- Command-building paths use cfg-to-Q conversions before sending requests to firmware.
- Response/event parsing paths use Q-to-cfg conversions before updating wiphy/cfg80211 state.
- Regulatory and band discovery logic depends on `qlink_utils_regrule_q2nl()`, band conversion, channel flag conversion, and channel width conversion.
- TLV parsing code uses the bitmap helper indirectly when checking validity masks.

## Risks
- Unknown enum values generally map to `-1`, `-EINVAL`, or a conservative default; callers must handle those results before storing into unsigned or narrower fields.
- `qlink_acl_data_cfg2q()` assumes the destination has enough trailing space for `n_acl_entries` MAC addresses.
- `qlink_chandef_q2cfg()` can produce a `NULL` `chdef->chan` if firmware reports a frequency unknown to the wiphy.
- Missing updates here when nl80211 or QLINK adds new widths, bands, or flags can hide capabilities from userspace.

## Test/build signals
- Build coverage verifies function prototypes against `qlink_util.h` and current cfg80211 types.
- Runtime signals include successful AP start/connect/scan/regulatory operations and absence of invalid-channel or unsupported-band warnings.
- Focused tests should exercise every enum branch, unknown values, regulatory flag combinations, and TLV/bitmap users with boundary bit indexes.
