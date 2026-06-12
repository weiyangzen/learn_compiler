# Research: sources/linux/net/mac80211/tests/util.c

## Purpose
This file provides shared KUnit test utilities for constructing a minimal mac80211 test `sdata` environment. It allocates an `ieee80211_sub_if_data`, a `wiphy`, and representative 2.4 GHz/5 GHz supported-band data so tests can exercise mac80211 code paths without a real driver device.

## Important APIs/Data Structures
The central API is `t_sdata_init(struct kunit_resource *resource, void *ctx)`, paired with `t_sdata_exit(struct kunit_resource *resource)`. The resource data is a `struct t_sdata` declared in `util.h`, containing the test `sdata`, `wiphy`, embedded `ieee80211_local`, caller context, and two supported-band objects.

Static data includes `channels_2ghz`, `channels_5ghz`, and `bitrates`, built by `CHAN2G()` and `CHAN5G()` helper macros. The file also defines `sband_capa_5ghz`, a STA/P2P-client capability table with HE and EHT capabilities, including MCS/NSS support for up to four streams.

## Control Flow
`t_sdata_init()` retrieves the current KUnit test, allocates the `struct t_sdata`, `ieee80211_sub_if_data`, and `wiphy`, then wires pointers so `sdata->local`, `local->hw.wiphy`, and `wdev.wiphy` all refer to the constructed objects. It names the interface `kunit`, sets it to station mode, initializes the default link, and installs 2.4 GHz and 5 GHz band pointers into the `wiphy`.

The function loops over the supported band range from 2 GHz through 5 GHz. For each active band, it sets the band id, duplicates rate tables and channel arrays, initializes VHT support on 5 GHz, and populates HT capability fields for non-6 GHz bands. After the loop, it calls `ieee80211_set_sband_iftype_data()` to attach the 5 GHz HE/EHT per-interface capability data.

`t_sdata_exit()` reverses ownership by freeing duplicated channel/rate arrays, then freeing the allocated `sdata`, `wiphy`, and `struct t_sdata`.

## Dependencies
The file includes Linux 802.11 definitions, public mac80211 headers, KUnit core and KUnit bug helpers, plus local `util.h`. It depends on allocation helpers such as `kzalloc_obj()`, `kmemdup()`, and `kfree()`, and on many ieee80211/nl80211 capability constants for HT/VHT/HE/EHT setup.

## Integration Points
The utility integrates with KUnit through the `kunit_resource` lifetime API and is consumed through the `T_SDATA(test)` macro from `util.h`. The generated objects connect to internal mac80211 structures (`ieee80211_sub_if_data`, `ieee80211_local`) and cfg80211-visible wireless hardware state (`wiphy`, supported bands). Tests that need station-mode sdata, channel/rate tables, or 5 GHz HE/EHT capabilities can use this helper instead of duplicating setup.

## Risks
The fixture is intentionally synthetic and only models a subset of hardware: 2.4 GHz channels 1-14, four 5 GHz channels, station/P2P-client iftype capability data, and up to four EHT streams. It does not initialize every field a full mac80211 runtime object may rely on. The setup duplicates `bitrates` before the switch and duplicates it again inside each band case, which is functional because the final pointer is freed once per band but leaves the first allocation overwritten and therefore leaked inside the fixture initialization path. Tests using this helper should avoid assuming AP mode, 6 GHz, complete regulatory data, or driver callbacks are present.

## Test/Build Signals
Build signal comes from compiling KUnit-enabled mac80211 tests against current internal structure layouts and capability constants. Runtime signal is indirect: tests using `T_SDATA(test)` should receive a non-null fixture and KUnit should clean it through `t_sdata_exit()`. Memory-leak checking would be a useful signal for the overwritten initial bitrate allocation.
