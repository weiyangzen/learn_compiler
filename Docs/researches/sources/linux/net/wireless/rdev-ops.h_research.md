# Research: sources/linux/net/wireless/rdev-ops.h

## Purpose

This header provides cfg80211 registered-device operation wrappers. Each inline function wraps a `struct cfg80211_ops` driver callback, emits tracepoints before and after the call, and in many cases supplies a consistent `-EOPNOTSUPP` fallback for optional operations.

## Important APIs/Data Structures

- Wrapper names follow the `rdev_<operation>()` pattern and map directly to `rdev->ops-><operation>()`.
- Covered operation families include power management, virtual interfaces, keys, AP/beacon control, stations, mesh paths, OCB, scans, authentication/association, IBSS, wiphy parameters, TX power, testmode, surveys, PMKSA, remain-on-channel, management TX, control port TX, CQM, management-frame registrations, antennas, scheduled scan, TDLS, P2P, NAN, MAC ACL, FT/critical protocol/channel switch, radar/CAC, coalesce, PMK, external auth, FTM responder stats, PMSR, OWE, mesh probing, TID configuration, SAR, color change, MLO link/station operations, hardware timestamping, TTLM, radio mask, ML reconfiguration, and EPCS.
- `struct cfg80211_registered_device` provides `rdev->wiphy` and `rdev->ops`.
- `trace_rdev_*` and `trace_rdev_return_*` macros/functions provide observability around driver calls.

## Control Flow

Most wrappers have a simple pattern: emit an entry tracepoint with the wiphy and operation arguments, call the driver operation with `&rdev->wiphy` plus translated arguments, emit a return tracepoint, and return the driver result. Void operations use `trace_rdev_return_void()`.

Optional wrappers initialize a default return value, usually `-EOPNOTSUPP`, call the driver only if the operation pointer is present, and trace the final result. Some optional void operations simply skip the callback when absent. A few wrappers add small validation or tracing variations: `rdev_scan()` rejects a request with zero SSIDs and non-null SSID storage, `rdev_dump_survey()` traces either a plain error or returned survey info, and cookie-returning operations trace cookies only when available.

## Dependencies

- Includes `<linux/rtnetlink.h>` and `<net/cfg80211.h>` for networking and cfg80211 types.
- Includes `"core.h"` for `struct cfg80211_registered_device`.
- Includes `"trace.h"` for all rdev tracepoint declarations.
- Requires the `struct cfg80211_ops` layout to match every wrapper call signature.

## Integration Points

- This header is included by cfg80211 implementation files that need to invoke driver operations while preserving tracepoint coverage.
- It is the local boundary between cfg80211 core logic and driver callbacks.
- OCB, PMSR, regulatory CAC handling, connection management, scan handling, NAN, MLO, and many other cfg80211 features call into drivers through these wrappers.
- Tracepoints exposed here are useful for debugging cfg80211-driver interactions without instrumenting every caller.

## Risks

- Because these are inline wrappers, a signature mismatch with `cfg80211_ops` breaks compile broadly.
- Many wrappers assume required ops are non-null; callers must check capability or only call them in paths where the callback is mandatory.
- Optional fallback behavior is per-wrapper. Changing a default from success to `-EOPNOTSUPP`, or vice versa, can alter userspace-visible behavior.
- Tracepoint argument drift can make diagnostics misleading even when driver behavior is correct.
- The large surface area makes mechanical updates error-prone when cfg80211 ops gain parameters, link IDs, or MLO-specific state.

## Test/Build Signals

- Full cfg80211 build coverage is the primary signal because every wrapper is type-checked against `struct cfg80211_ops`.
- Tracepoint build and runtime tracing should verify entry/return events still format correct arguments.
- Feature-specific tests should exercise optional-op absence for NAN scheduling, radar background, PMSR abort/start, MLO link station changes, hardware timestamping, TTLM, and other fallback paths.
- Static analysis can catch unchecked optional callbacks if callers bypass these wrappers or call wrappers that assume mandatory operations.
