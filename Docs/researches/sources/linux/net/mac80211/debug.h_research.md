# Research: sources/linux/net/mac80211/debug.h

## Purpose
`debug.h` centralizes mac80211 logging macros and compile-time feature toggles for subsystem-specific debug output. It lets call sites use semantic macros such as `mlme_dbg()`, `sta_dbg()`, `ps_dbg()`, and `link_err()` without open-coding Kconfig checks or message prefixes.

## Important APIs/Data Structures
The file defines `MAC80211_*_DEBUG` constants from corresponding `CONFIG_MAC80211_*_DEBUG` options. It declares trace-capable message hooks (`__sdata_info()`, `__sdata_dbg()`, `__sdata_err()`, `__wiphy_dbg()`) under `CONFIG_MAC80211_MESSAGE_TRACING`. The main API is macro-based: `sdata_info()`, `sdata_err()`, `sdata_dbg()`, `link_info()`, `link_err()`, `link_err_once()`, `link_id_info()`, `link_dbg()`, and category-specific debug macros.

## Control Flow
At compile time the header selects either message-tracing functions or direct kernel logging primitives. Runtime category debug macros evaluate their Kconfig-derived boolean before printing. Link-aware macros include `[link N]` only when the VIF is an MLD; otherwise they preserve legacy per-interface messages. Rate-limited variants combine the category flag with `net_ratelimit()`.

## Dependencies
The header depends on `linux/once_lite.h` for `DO_ONCE_LITE`, `net/cfg80211.h` for wireless types, and mac80211 structures passed through macro arguments. It assumes `ieee80211_vif_is_mld()` and `sdata->name` are available at inclusion points.

## Integration Points
This header is consumed throughout mac80211 for consistent log formatting. Message tracing integrates with trace infrastructure when enabled, while non-tracing builds fall back to `pr_info()`, `pr_debug()`, `pr_err()`, and `wiphy_dbg()`.

## Risks
Because most APIs are macros, arguments may be evaluated inside conditional logic and must be valid expressions in all build configurations. Link-aware macros dereference `link->sdata`, so they require live link objects. Kconfig-disabled categories compile to calls with a false print condition rather than removing all argument expressions, so expensive side-effect expressions should not be passed casually.

## Test/Build Signals
Build signals are mostly compile-time: combinations of message tracing and each debug Kconfig should compile cleanly. Runtime signals include correctly prefixed MLD link messages, no duplicate `link_err_once()` output after the first call, and rate-limited output respecting `net_ratelimit()`.
