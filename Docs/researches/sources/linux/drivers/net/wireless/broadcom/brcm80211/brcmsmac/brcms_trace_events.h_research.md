# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/brcms_trace_events.h

## Purpose
This header aggregates all brcmsmac trace headers and provides no-op trace helper definitions when Broadcom tracing is disabled.

## Important APIs/Data Structures
When `CONFIG_BRCM_TRACING` is not set, it redefines `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` to emit static inline no-op `trace_<name>()` functions. It then includes `brcms_trace_brcmsmac.h`, `brcms_trace_brcmsmac_tx.h`, and `brcms_trace_brcmsmac_msg.h`.

## Control Flow
The header controls compile-time trace behavior. In no-tracing builds, trace call sites compile away to inline functions. In tracing builds, the included trace headers retain normal Linux tracepoint semantics.

## Dependencies
It depends on Linux types, device and tracepoint headers, and `mac80211_if.h` for brcmsmac types referenced by trace prototypes.

## Integration Points
Driver implementation files include this one header for all brcmsmac trace helpers. `brcms_trace_events.c` includes it after defining `CREATE_TRACE_POINTS` to instantiate tracepoints.

## Risks
The no-op macro signatures must match the tracepoint prototypes or no-tracing builds can diverge from tracing builds. Include guards and trace multi-read behavior must remain compatible with Linux tracepoint generation.

## Test/Build Signals
Build matrices should include tracing enabled and disabled. Runtime signals with tracing enabled are availability of `brcmsmac`, `brcmsmac_tx`, and `brcmsmac_msg` trace systems.
