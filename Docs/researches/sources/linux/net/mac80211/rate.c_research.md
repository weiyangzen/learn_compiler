# Research: sources/linux/net/mac80211/rate.c

## Purpose

`rate.c` implements the generic mac80211 software rate-control framework. It registers/selects algorithms, initializes per-station rate state, routes TX status and update notifications, applies user rate masks, builds TX retry tables, provides low-rate fallback paths, and manages debugfs naming.

## Important APIs/Data Structures

- `ieee80211_rate_control_register()` and `ieee80211_rate_control_unregister()` maintain the global algorithm list.
- `ieee80211_init_rate_ctrl_alg()` selects and allocates a rate controller for a local device.
- `rate_control_rate_init()`, `rate_control_rate_init_all_links()`, and `rate_control_rate_update()` initialize and refresh station/link RC state.
- `rate_control_get_rate()` asks the selected controller for a rate and fills legacy TX rate arrays when hardware does not support RC tables.
- `ieee80211_get_tx_rates()` exports final TX-rate extraction/fallback for drivers.
- `rate_control_set_rates()` installs an RCU-protected `struct ieee80211_sta_rates` table.
- `struct rate_control_alg` wraps registered `rate_control_ops`.
- `struct rate_control_ref` owns selected ops and controller-private state.

## Control Flow

Algorithm selection uses the requested name, module parameter default, and built-in config default in order. Initialization refuses changes while interfaces are open, skips software RC when hardware has rate control, and allocates `rate_control_ref` plus algorithm private data otherwise.

Per-station initialization computes NSS, rejects current software RC for MLO, finds the channel band from the channel context, handles S1G specially, calls algorithm `rate_init()`, and marks the STA as rate-control initialized. TX status calls `tx_status_ext()` when available, falls back to old SKB-based status, and is serialized by `sta->rate_ctrl_lock`.

TX rate selection first clears rate slots, handles management/no-ACK/min-rate/multicast low-rate paths, skips software RC for hardware RC, calls algorithm `get_rate()` for initialized STAs, and finally fills/fixes the rate list if hardware lacks RC table support. Mask application constrains legacy, HT MCS, and VHT MCS rates to configured masks and station capabilities, trying lower then higher alternatives.

## Dependencies

The file depends on `rate_control_ops` from mac80211, `sta_info`, channel contexts, supported-band data, driver station RC update callbacks, RCU-protected station rate tables, debugfs helpers, module parameters, and kernel synchronization primitives including mutexes and spinlocks.

## Integration Points

Rate control sits between mac80211 TX and specific algorithms such as minstrel HT. Drivers interact through `ieee80211_get_tx_rates()`, hardware RC capability flags, and station rate table update callbacks. User-configured masks from interface state are enforced before rates reach drivers. Debugfs exposes the selected algorithm name and delegates algorithm-specific debugfs setup.

## Risks

MLO is explicitly unsupported by software RC in this path, so accidental calls warn and return. Mask fallback can still leave a selected rate unchanged if no suitable masked alternative exists. `rate_control_set_rates()` relies on mac80211 serialization around calls, using RCU replacement without extra locking. Low-rate selection must respect no-CCK, basic rates, multicast override, and S1G special handling.

## Test/Build Signals

Build signals include `rate_control_ops` signature drift, station/link struct changes, and TX info field changes. Runtime signals include duplicate algorithm registration WARNs, missing channel context WARNs, invalid TX status without SKB/ext status, no supported low-rate WARNs, and out-of-range rate index WARNs. Useful tests cover algorithm registration/selection fallback, station init/update/status, user mask enforcement for legacy/HT/VHT, no-ACK/min-rate fallback, multicast rates, RC table installation, and deinitialization cleanup.
