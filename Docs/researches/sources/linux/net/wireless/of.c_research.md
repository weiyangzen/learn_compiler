# Research: sources/linux/net/wireless/of.c

## Purpose

This file applies device-tree frequency limits to a `wiphy`. It reads the `ieee80211-freq-limit` property from the device node and disables registered channels outside the configured ranges.

## Important APIs/Data Structures

- `wiphy_read_of_freq_limits(struct wiphy *wiphy)` is the exported entry point. It reads, validates, converts, and applies the device-tree property.
- `wiphy_freq_limits_apply()` iterates all supported bands and channels, disabling channels that do not match any configured limit.
- `wiphy_freq_limits_valid_chan()` checks whether a 20 MHz channel centered on `chan->center_freq` fits any `struct ieee80211_freq_range`.
- `struct ieee80211_freq_range` stores start/end frequency in kHz.
- `struct ieee80211_supported_band` and `struct ieee80211_channel` are mutated through channel flags, especially `IEEE80211_CHAN_DISABLED`.

## Control Flow

`wiphy_read_of_freq_limits()` first obtains the backing device and device node. If either is missing, it returns without changing channels. It looks for `ieee80211-freq-limit`, requires a non-empty list of u32 pairs, allocates one `ieee80211_freq_range` per pair, and parses start/end kHz values through `of_prop_next_u32()`.

Each parsed range must have nonzero start and end values and `start < end`. Once parsing succeeds, `wiphy_freq_limits_apply()` walks each available nl80211 band and each channel in the band. Already disabled channels are skipped. For each enabled channel, `wiphy_freq_limits_valid_chan()` asks `cfg80211_does_bw_fit_range()` whether a 20 MHz bandwidth centered at the channel fits one of the configured ranges. Channels outside all ranges are marked disabled.

The allocated ranges are freed on both success and failure. Parse or allocation errors are logged with `dev_err()`.

## Dependencies

- Includes `<linux/of.h>` for device-tree property access.
- Includes `<net/cfg80211.h>` for wiphy, channel, band, and frequency helpers.
- Includes `"core.h"` for project-local allocation helpers such as `kzalloc_objs()`.
- Relies on `cfg80211_does_bw_fit_range()` to handle frequency-range containment.

## Integration Points

- Called during wiphy/device initialization to apply board-specific or platform-specific RF restrictions before normal operation.
- Integrates with later regulatory handling by pre-disabling channels through `IEEE80211_CHAN_DISABLED`; regulatory code generally respects existing disabled state.
- The property format is part of the firmware/device-tree contract: pairs of start/end frequencies in kHz under `ieee80211-freq-limit`.

## Risks

- The implementation assumes a fixed 20 MHz bandwidth when checking each channel, so extremely narrow or non-20 MHz channel use cases may not be represented precisely.
- Malformed property data disables nothing; the function logs and returns rather than applying partial ranges.
- Only existing enabled channels are evaluated. Channels already disabled by the driver or earlier setup remain disabled and are not diagnosed.
- Incorrect device-tree frequency units or endianness handling in firmware data would silently produce broad disablement or validation failure.

## Test/Build Signals

- Build coverage should validate device-tree and cfg80211 helper availability.
- Unit-style tests can provide device nodes with absent, empty, odd-length, invalid, and valid `ieee80211-freq-limit` properties.
- Runtime signals include `pr_debug()` lines for disabled frequencies and `dev_err()` lines for malformed properties or allocation/parse failures.
- Hardware/platform testing should verify that channels outside declared OF ranges do not appear as usable to userspace.
