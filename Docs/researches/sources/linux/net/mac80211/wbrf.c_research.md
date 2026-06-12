# Research: sources/linux/net/mac80211/wbrf.c

## Purpose

`wbrf.c` integrates mac80211 with the ACPI AMD WiFi Band Exclusion Interface. It detects whether the platform supports WBRF producer records and reports/removes active WLAN channel frequency ranges so platform firmware can avoid interference.

## Important APIs and Data Structures

- `ieee80211_check_wbrf_support()` initializes `local->wbrf_supported` from the parent device.
- `ieee80211_add_wbrf()` and `ieee80211_remove_wbrf()` publish or remove channel ranges.
- Helpers `get_chan_freq_boundary()` and `get_ranges_from_chandef()` convert `struct cfg80211_chan_def` center frequencies and bandwidths into `struct wbrf_ranges_in_out` records.
- Important state includes `struct ieee80211_local`, `struct wiphy`, `struct cfg80211_chan_def`, and WBRF range records.

## Control Flow

Support detection checks that the wiphy and parent device exist, then queries ACPI producer support. Add/remove calls return immediately when support is absent, derive one range from `center_freq1`, derive a second range for 80+80 MHz operation from `center_freq2`, and pass the ranges to `acpi_amd_wbrf_add_remove()` with the appropriate operation code.

## Dependencies

The file depends on `<linux/acpi_amd_wbrf.h>`, unit conversion macros from `<linux/units.h>`, cfg80211 channel-width helpers, and internal mac80211 state from `ieee80211_i.h`.

## Integration Points

Channel start/stop or channel-context users can call add/remove when WLAN activity changes. The integration boundary is the parent device under the wiphy, because the ACPI WBRF API is device-oriented rather than VIF-oriented.

## Risks

Frequency conversion crosses MHz, kHz, and Hz units; unit mistakes would publish wrong exclusion ranges. 80+80 MHz requires two disjoint records, while other widths require exactly one. Calls assume `local->hw.wiphy->dev.parent` remains valid after support probing. There is no explicit error handling for the ACPI add/remove call in this file, so failures are not propagated to channel setup paths.

## Test and Build Signals

Build signals include availability of ACPI WBRF headers and cfg80211 channel definitions. Runtime signals include `local->wbrf_supported` matching platform support, correct Hz start/end ranges for 20/40/80/160/320 and 80+80 channel definitions, and balanced add/remove calls when channel contexts are created and destroyed.
