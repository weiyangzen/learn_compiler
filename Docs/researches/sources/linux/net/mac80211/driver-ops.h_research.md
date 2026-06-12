# Research: sources/linux/net/mac80211/driver-ops.h

## Purpose
`driver-ops.h` defines the inline wrapper layer around `struct ieee80211_ops`. It gives mac80211 a consistent call pattern for driver callbacks: validate object state, assert context, emit tracepoints, call optional callbacks conditionally, and provide standardized default return values.

## Important APIs/Data Structures
Key helpers are `check_sdata_in_driver()` and `get_bss_sdata()`. The file declares non-inline wrappers implemented in `driver-ops.c` and defines many inline wrappers for scanning, configuration, multicast filters, key sequence, thresholds, station updates, debugfs hooks, surveys, flush, ROC, TDLS, channel switch, NAN, TWT, traffic control, MLO activation, EML operation mode, and more. It primarily manipulates `struct ieee80211_local`, `struct ieee80211_sub_if_data`, `struct ieee80211_sta`, `struct sta_info`, `struct ieee80211_link_data`, and driver ops.

## Control Flow
Inline wrappers usually start with `might_sleep()` and `lockdep_assert_wiphy()` where applicable, normalize AP VLANs through `get_bss_sdata()`, reject VIFs not marked `IEEE80211_SDATA_IN_DRIVER`, trace entry, call the driver callback if present, trace the return value, and return a default such as `0`, `false`, or `-EOPNOTSUPP`. Some wrappers also enforce interface type checks, active-link checks, FIPS restrictions, or uploaded-station checks.

## Dependencies
The header depends on `<net/mac80211.h>`, `linux/fips.h`, mac80211 internals, and trace definitions. Debugfs wrapper declarations depend on `CONFIG_MAC80211_DEBUGFS`; power-management wrappers depend on `CONFIG_PM`; IPv6 notification depends on `CONFIG_IPV6`.

## Integration Points
This is the primary integration surface between mac80211 core logic and hardware drivers. It is included by channel management, debugfs, MLME, station, TX/RX, scan, and management code so that driver callbacks are never called ad hoc.

## Risks
Because many wrappers are inline, behavior changes affect many call sites at compile time. Default return values must match caller expectations; returning `0` for unsupported optional callbacks can mean success, while `-EOPNOTSUPP` can trigger fallback behavior. Some NAN wrappers call `check_sdata_in_driver()` without using its return value, unlike most wrappers. FIPS gating in key/rekey wrappers silently disables crypto offload paths when enabled.

## Test/Build Signals
Build coverage should include many Kconfig combinations: debugfs on/off, PM on/off, IPv6 on/off, FIPS-capable builds, and drivers with sparse callback sets. Runtime signals include tracepoints surrounding driver calls, lockdep staying quiet, unsupported callbacks returning expected defaults, and no `check-sdata-in-driver` WARNs in valid lifecycles.
