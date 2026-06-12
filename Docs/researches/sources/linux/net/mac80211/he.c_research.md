# Research: sources/linux/net/mac80211/he.c

## Purpose

`he.c` handles High Efficiency (802.11ax/HE) capability parsing and selected HE runtime updates for mac80211 stations and BSS configuration. It converts peer HE capability, operation, spatial reuse, and 6 GHz capability IEs into mac80211 station/link state, intersects peer MCS/NSS support with local capabilities, and provides exported OMI bandwidth preparation/finalization helpers for drivers.

## Important APIs/Data Structures

- `_ieee80211_he_cap_ie_to_sta_he_cap()` is the core HE capability parser using an explicit local HE capability pointer.
- `ieee80211_he_cap_ie_to_sta_he_cap()` selects local HE capabilities from the supported band/interface type, then delegates to the core parser.
- `ieee80211_he_op_ie_to_bss_conf()` copies HE operation parameters into `vif->bss_conf.he_oper`.
- `ieee80211_he_spr_ie_to_bss_conf()` parses HE spatial reuse into `vif->bss_conf.he_obss_pd`.
- `ieee80211_prepare_rx_omi_bw()` and `ieee80211_finalize_rx_omi_bw()` coordinate peer RX bandwidth changes requested through OMI.
- `struct ieee80211_sta_he_cap`, `struct ieee80211_he_cap_elem`, `struct ieee80211_he_6ghz_capa`, `struct link_sta_info`, and `struct ieee80211_link_sta` are the main station capability/state objects.

## Control Flow

The HE capability parser clears the target station HE capability first. It returns early if there is no peer HE IE, no local capability pointer, or local HE is disabled. It then computes the expected MCS/NSS and PPE threshold lengths, rejects short IEs, copies fixed and variable HE fields, and marks `has_he`.

After copying peer data, it updates maximum bandwidth and current bandwidth using existing station bandwidth helpers. For 6 GHz operation, it applies `ieee80211_update_from_he_6ghz_capa()`, which derives SMPS mode and maximum A-MSDU length from 6 GHz capability bits and recalculates aggregates.

MCS intersection proceeds per two-bit MCS/NSS field. The peer TX map is limited by local RX support, and peer RX is limited by local TX support. Optional 160 MHz and 80+80 MHz maps are intersected only if both peer and local capabilities advertise the width; otherwise peer support for unsupported widths is disabled and the peer capability bit is cleared.

HE operation and spatial reuse parsing are direct structure translations into BSS config. Spatial reuse optional fields are consumed according to `he_sr_control` flags.

OMI bandwidth handling uses a staged model. `prepare` validates link/station/channel context, rejects duplicate staging, enforces paired API sequencing, and applies either TX-side narrowing immediately or RX-side widening immediately. `finalize` completes the complementary side, updating rate control or channel-context minimum definitions as needed.

## Dependencies

- Includes `ieee80211_i.h` for mac80211 private structures and prototypes.
- Includes `rate.h` for rate-control update notifications.
- Uses cfg80211/mac80211 HE definitions and helpers such as `ieee80211_he_mcs_nss_size()`, `ieee80211_he_ppe_size()`, and `ieee80211_get_he_iftype_cap_vif()`.
- OMI helpers depend on RCU/wiphy-safe dereferencing via `sdata_dereference()`, channel contexts, and `ieee80211_recalc_chanctx_min_def()`.
- Exported OMI functions use tracepoints and `EXPORT_SYMBOL_GPL`.

## Integration Points

- Prototypes are declared in the HE section of `ieee80211_i.h`.
- IBSS and managed/AP station setup paths can use the capability conversion routines when processing peer IEs.
- BSS configuration updated here is later reported to drivers via normal BSS info change paths.
- OMI bandwidth changes integrate with driver-visible `struct ieee80211_link_sta`, rate control (`rate_control_rate_update()`), and channel context minimum bandwidth recalculation.

## Risks

- HE IE length calculation must exactly match element layout; incorrect `mcs_nss_size` or PPE size handling can reject valid peers or read past the IE.
- The MCS intersection edits the stored peer maps in place, so callers must treat `link_sta->pub->he_cap` as negotiated capability rather than raw peer advertisement.
- 6 GHz capability handling changes aggregate limits and SMPS state; missing recalculation would affect throughput and correctness.
- OMI prepare/finalize must be called in pairs. The code warns and rejects inconsistent staging/TX/RX state, but driver misuse can leave bandwidth state stale.
- NAN data interfaces are explicitly rejected in the HE parser because they inherit capabilities differently.

## Test/Build Signals

- Build coverage should catch changes in HE capability structures, BSS config fields, and exported OMI API signatures.
- Capability parsing tests should cover short IEs, PPE-present IEs, 80 MHz-only peers, 160 MHz peers with/without local support, 80+80 cases, and 6 GHz capability variants.
- Runtime signals include rate-control update notifications on OMI bandwidth changes and aggregate recalculation after max A-MSDU changes.
- Warnings from OMI helpers indicate invalid link lookup, missing channel context, or broken prepare/finalize pairing.
