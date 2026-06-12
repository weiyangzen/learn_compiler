# Research: sources/linux/net/mac80211/trace_msg.h

## Purpose
This header declares optional message-level tracepoints for mac80211 when `CONFIG_MAC80211_MESSAGE_TRACING` is enabled. It converts printf-style mac80211 log messages into structured trace events in the `mac80211_msg` trace system.

## Important APIs/Data Structures
The core event class is `mac80211_msg_event`, taking `struct va_format *vaf`. It stores one dynamic string field with `__vstring(msg, vaf->fmt, vaf->va)`, assigns it with `__assign_vstr()`, and prints it as a plain string.

Three concrete events derive from that class: `mac80211_info`, `mac80211_dbg`, and `mac80211_err`. They are emitted by wrappers in `trace.c` through generated functions such as `trace_mac80211_info()`.

## Control Flow
All declarations are guarded by `CONFIG_MAC80211_MESSAGE_TRACING`. The trace include guard follows the standard `TRACE_HEADER_MULTI_READ` pattern. When enabled, the header declares the common event class, defines the three message events, sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` to allow trace generation, and includes `<trace/define_trace.h>`.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<net/mac80211.h>`, and local `ieee80211_i.h`. It depends on Linux trace-event support for variadic string capture and on `struct va_format` supplied by the calling wrapper.

## Integration Points
`trace.c` includes this header with `CREATE_TRACE_POINTS` so the tracepoints are defined once. The message wrappers `__sdata_info()`, `__sdata_dbg()`, `__sdata_err()`, and `__wiphy_dbg()` format normal kernel log messages and also emit these trace events, allowing dynamic tracing of messages that may otherwise be controlled by printk settings.

## Risks
The event captures formatted variadic arguments, so callers must provide a live `va_format` and `va_list` for the duration of trace assignment. Because the tracepoint stores the rendered message string, message contents may include interface identifiers or operational details visible to trace readers. This header is compiled only when message tracing is configured, so code paths depending on these events need config-aware validation.

## Test/Build Signals
With `CONFIG_MAC80211_MESSAGE_TRACING` disabled, the header should contribute no trace events. With it enabled, successful build confirms trace generation for `mac80211_msg:*` events, and runtime validation is that info/debug/error wrappers in `trace.c` produce corresponding trace records containing the formatted message text.
