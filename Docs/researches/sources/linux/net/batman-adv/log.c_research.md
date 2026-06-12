# Research: sources/linux/net/batman-adv/log.c

## Purpose
Implements the debug logging sink for batman-adv by forwarding formatted debug messages to the tracing infrastructure.

## Important APIs/data structures
The only function is `batadv_debug_log(struct batadv_priv *bat_priv, const char *fmt, ...)`. It wraps variadic arguments in `struct va_format` and calls `trace_batadv_dbg()`.

## Control flow
The function starts a `va_list`, prepares `vaf.fmt` and `vaf.va`, emits a trace event, ends the argument list, and returns 0. Filtering and rate limiting happen in macros from `log.h` before this function is called.

## Dependencies
Depends on `log.h`, `main.h`, Linux varargs support, and `trace.h` for `trace_batadv_dbg()`.

## Integration points
All `batadv_dbg()` and `batadv_dbg_ratelimited()` calls in this subset ultimately route here when debug support is enabled and the log level mask allows the message.

## Risks
Formatting correctness depends on callers using valid printf-style arguments; the header annotates the prototype for compile-time checking. Since this path feeds tracing, it should avoid side effects beyond log emission.

## Test/build signals
Build must include trace event definitions and the debug prototype when `CONFIG_BATMAN_ADV_DEBUG` is enabled. Runtime verification can enable debug levels and tracepoints, then confirm OGM/BLA/DAT/gateway messages appear.
