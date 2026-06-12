# Research: sources/linux/net/mac80211/trace.c

## Purpose
This file instantiates mac80211 tracepoints and, when message tracing is enabled, provides printf-style wrappers that send mac80211 informational, debug, and error messages to both normal kernel logging and trace events. It is the C translation unit that defines the tracepoint storage generated from `trace.h` and `trace_msg.h`.

## Important APIs/Data Structures
The key build-time API is `CREATE_TRACE_POINTS` before including `trace.h` and `trace_msg.h`; this makes the tracepoint declarations produce definitions in this file. Under `CONFIG_MAC80211_MESSAGE_TRACING`, it defines `__sdata_info()`, `__sdata_dbg()`, `__sdata_err()`, and `__wiphy_dbg()`.

Each message wrapper uses `struct va_format` plus `va_list` to preserve the original format string and arguments for both printk-style output and tracepoint emission. The emitted tracepoints are `trace_mac80211_info()`, `trace_mac80211_dbg()`, and `trace_mac80211_err()`.

## Control Flow
When sparse checking is not active, the file includes cfg80211, driver-ops, debug, and trace headers. If message tracing is configured, each wrapper initializes a `va_format`, starts the variadic argument list, optionally prints through `pr_info()`, `pr_debug()`, `pr_err()`, or `wiphy_dbg()`, emits the matching tracepoint, and then ends the variadic argument list.

`__sdata_dbg()` and `__wiphy_dbg()` accept a `print` flag that controls whether the message also goes to normal debug logging; tracing still occurs regardless of that flag. `__sdata_info()` and `__sdata_err()` always print and trace.

## Dependencies
The file depends on `<linux/module.h>` due to a noted tracepoint include issue, and on cfg80211/mac80211 internal headers when not compiled under sparse. Message wrappers depend on `CONFIG_MAC80211_MESSAGE_TRACING`, `struct wiphy`, printk helpers, and the trace events declared in `trace_msg.h`.

## Integration Points
The include of `trace.h` defines the main `mac80211` trace system, and `trace_msg.h` defines the `mac80211_msg` trace system. The message wrapper functions are integration points for mac80211 debug macros or logging paths that want messages visible in ftrace/perf trace streams in addition to the kernel log.

## Risks
Variadic logging wrappers must not use the `va_list` after `va_end()`, and trace emission must happen while the `va_format` still points at a live argument list. The file is excluded under `__CHECKER__` because tracepoint macros are difficult for sparse, so sparse coverage does not validate this compilation path. Enabling message tracing increases runtime observability but can also expose formatted operational messages through trace buffers.

## Test/Build Signals
Build signals include successful tracepoint generation from `trace.h` and `trace_msg.h`, with this file as the single definition unit due to `CREATE_TRACE_POINTS`. With `CONFIG_MAC80211_MESSAGE_TRACING=y`, runtime signal is that calls to the wrapper functions produce normal kernel log messages where requested and matching `mac80211_msg` trace events.
