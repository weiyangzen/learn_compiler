# Research: sources/linux/drivers/net/wireless/silabs/wfx/wfx.h

## Purpose
This header defines the shared private state for the Silabs WFX driver and provides helper routines for mapping between mac80211 objects and WFX driver objects.

## Important APIs/data structures
`struct wfx_dev` is the device-wide object. It stores platform data, device and mac80211 handles, up to two VIF pointers, hardware bus callbacks, firmware readiness, HIF state, scan/configuration mutexes, TX pending state, RX/TX statistics, and the bottom-half workqueue. `struct wfx_vif` is per-interface state embedded in `ieee80211_vif::drv_priv`; it tracks channel, interface ID, link map, PM completion, beacon loss work, four TX queues, TX policy cache, scan state, and remain-on-channel work. Helpers include `wvif_to_vif`, `wdev_to_wvif`, `wvif_iterate`, `wvif_count`, `memreverse`, and `memzcmp`.

## Control flow
The helpers are inline and defensive. `wdev_to_wvif` validates the VIF index, uses `array_index_nospec`, checks the array slot, and returns `drv_priv`. `wvif_iterate` walks the VIF slots after a current marker. `wvif_count` counts active interfaces. `memreverse` swaps bytes in place, and `memzcmp` reports whether a buffer is all zeroes.

## Dependencies
The header depends on Linux completion/workqueue/mutex/nospec APIs, mac80211 types, and local WFX headers for bottom-half, TX data, main platform data, queues, and HIF TX command state.

## Integration points
Most WFX modules include this header to access `struct wfx_dev` and `struct wfx_vif`. Tracepoints in `traces.h` also rely on `wvif_iterate` and queue members.

## Risks
The driver is structurally limited to two VIFs. Misuse of `drv_priv` casts can corrupt mac80211-private state. `memzcmp` returns the `memcmp` value after the first byte, so callers must treat nonzero generically rather than as ordering.

## Test/build signals
Build signals are successful compilation of all WFX modules that embed or dereference `struct wfx_dev` and `struct wfx_vif`. Runtime signals are correct multi-VIF iteration, no out-of-bounds VIF access, and sane scan/TX behavior.
