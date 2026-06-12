# Research: sources/linux/net/mac80211/trace.h

## Purpose
This header declares the main `mac80211` tracepoint system. It captures driver callback entry/return events, driver-called mac80211 API events, and selected internal state transitions such as queue wake/stop. The tracepoints provide structured observability for mac80211 behavior without adding handwritten logging at each call site.

## Important APIs/Data Structures
The primary APIs are Linux tracepoint macros: `DECLARE_EVENT_CLASS()`, `DEFINE_EVENT()`, and `TRACE_EVENT()`. Common field/print helper macros include `LOCAL_ENTRY`, `STA_ENTRY`, `VIF_ENTRY`, `CHANDEF_ENTRY`, `CHANCTX_ENTRY`, `KEY_ENTRY`, and `AMPDU_ACTION_ENTRY`, with matching assign and print macros.

The header records data from key mac80211/cfg80211 structures: `ieee80211_local`, `ieee80211_sub_if_data`, `ieee80211_sta`, `ieee80211_link_sta`, `ieee80211_bss_conf`, `ieee80211_chanctx`, `cfg80211_chan_def`, `ieee80211_key_conf`, `ieee80211_ampdu_params`, and several NAN, TDLS, TWT, and multi-link structures. It also defines packed trace-only helper structs such as `trace_vif_entry`, `trace_chandef_entry`, and `trace_switch_entry` for dynamic arrays in channel-context switch events.

## Control Flow
At compile time the include guard and `TRACE_HEADER_MULTI_READ` pattern allow Linux trace infrastructure to include the header more than once. The header first establishes reusable event classes for common shapes: local-only events, local plus sdata, local plus sdata address, local plus u32, station events, channel-context events, channel-switch events, release-buffer events, and station-flag events.

It then declares a broad set of driver callback tracepoints with `drv_*` names. These cover lifecycle (`drv_start`, `drv_stop`, suspend/resume), interface operations, configuration changes, key setup and TKIP key updates, scanning, station state, queue parameters, TSF, AMPDU, survey/flush, channel contexts, AP/IBSS/NAN/PMSR/TDLS/TWT, multi-link operations, and newer EML/TTLM/NAN schedule hooks.

The second major section declares API tracepoints with `api_*` names for calls from drivers into mac80211, including BA sessions, hardware restart, connection/beacon loss, scan completion, channel-switch completion, RSSI/CQM, GTK rekey, EOSP, radar, SMPS, and OMI bandwidth handling. The final internal section traces queue stop/wake and selected driver negotiation/preparation events.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<net/mac80211.h>`, and local `ieee80211_i.h`. It depends on the Linux trace-event code generator and finishes by setting `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` before including `<trace/define_trace.h>`. It also relies on many constants and structure fields from nl80211, cfg80211, and mac80211 internals.

## Integration Points
Driver operation wrappers can call generated functions such as `trace_drv_config()`, `trace_drv_set_key()`, or `trace_drv_update_tkip_key()` to emit structured records around hardware callbacks. Driver-called public APIs can emit `trace_api_*` events. Shared macros standardize how wiphy names, interface names/types, station addresses, channel definitions, channel contexts, and key metadata appear across tracepoints.

The generated trace events integrate with ftrace/perf and kernel tracefs under the `mac80211` trace system. `trace.c` is the defining compilation unit when `CREATE_TRACE_POINTS` is set.

## Risks
Tracepoint field assignments dereference many input pointers and nested structure fields, so callers must only emit events with valid objects matching the tracepoint contract. Dynamic array sizes derive from runtime values such as SSID length, ARP address count, or number of channel-context switch entries; those values must remain bounded and consistent with copied data. Because this header is tied closely to internal structures, mac80211 structure churn can break build or silently alter trace semantics. Some print formats include newlines and some entries store fields that are not printed, so consumers should prefer structured trace fields over only the formatted text.

## Test/Build Signals
Build signal is strong: trace headers fail compilation if event prototypes, field types, or referenced structure members are stale. Runtime signal is the presence of generated `mac80211:*` trace events in tracefs/perf and meaningful records when driver callbacks or mac80211 APIs are exercised. Useful validation includes enabling representative driver, API, channel-context, key/TKIP, queue, and multi-link tracepoints and confirming that event fields match the objects passed by call sites.
