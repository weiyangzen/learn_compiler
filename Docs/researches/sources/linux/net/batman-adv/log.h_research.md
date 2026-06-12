# Research: sources/linux/net/batman-adv/log.h

## Purpose
Defines batman-adv debug levels, debug setup/cleanup hooks, debug logging macros, and info/error wrappers that also print to the kernel log.

## Important APIs/data structures
`enum batadv_dbg_level` defines masks for BATMAN, ROUTES, TT, BLA, DAT, MCAST, TP_METER, and ALL. With `CONFIG_BATMAN_ADV_DEBUG`, the header declares debug log setup/cleanup and `batadv_debug_log()`. Without debug support, setup/cleanup and `_batadv_dbg()` become no-ops. Macros `batadv_dbg()`, `batadv_dbg_ratelimited()`, `batadv_info()`, and `batadv_err()` are the public logging surface.

## Control flow
`_batadv_dbg()` checks `bat_priv->log_level` against the requested mask and optionally `net_ratelimit()` before calling `batadv_debug_log()`. `batadv_info()` and `batadv_err()` emit both to the debug buffer and to `pr_info()`/`pr_err()` with the mesh interface name.

## Dependencies
Uses Linux atomic operations, bit masks, printk, ratelimiting, compiler format annotations, and `main.h` for `struct batadv_priv`.

## Integration points
Every major subsystem in this subset uses these macros for diagnostics. Info/error wrappers are used for user-visible interface lifecycle and loop-detection messages.

## Risks
Logging macros evaluate arguments inside conditional blocks but still require valid `bat_priv`/`net_dev` when invoked. Excessive non-rate-limited debug output can be costly on hot paths if log levels are enabled. Debug-disabled builds must preserve type-checking enough to avoid bitrot.

## Test/build signals
Build matrix should include debug enabled and disabled. Runtime signals include log-level gated trace output, ratelimited messages, and kernel info/error lines for hard-interface events.
