# Research: sources/gcc/libsanitizer/lsan/lsan_common.cpp

## Purpose
This file is the core LeakSanitizer engine. It owns common flag initialization, suppression handling, root-region registration, stop-the-world leak scanning, leak classification, and the exported `__lsan_*` control APIs.

## Important APIs/data structures
- `Flags lsan_flags` stores runtime behavior toggles from `lsan_flags.inc`.
- `LeakSuppressionContext` parses suppressions, matches stacks/modules/files/functions, and remembers suppressed stack IDs.
- `Frontier` is an `InternalMmapVector<uptr>` used for reachability flood-fill.
- `LeakReport` aggregates `LeakedChunk` entries into grouped `Leak` records and optional `LeakedObject` rows.
- `RootRegions` tracks user-registered root ranges guarded by `global_mutex`.

## Control flow
- `InitCommonLsan()` initializes suppressions and platform modules only when `detect_leaks` is enabled.
- `CheckForLeaksOnce()` captures caller TID/SP, invokes `LockStuffAndStopTheWorld(CheckForLeaksCallback, ...)`, builds a `LeakReport`, applies suppressions, and may rerun up to 8 times when new suppressed stacks could hide indirect leaks.
- `CheckForLeaksCallback()` classifies chunks via roots, globals, stacks, TLS, root regions, and platform allocations, then collects leaks and resets per-chunk tags for future runs.
- The extern `C` hooks implement `__lsan_ignore_object`, root-region registration, per-thread disable/enable, and recoverable or fatal leak-check entry points.

## Dependencies
The file depends on `lsan_common.h` plus sanitizer-common subsystems for flags, thread registry, procmaps, stack depot, symbolization, suppressions, and TLS iteration. Platform-specific behavior is delegated through `InitializePlatformSpecificModules`, `ProcessGlobalRegions`, `ProcessPlatformSpecificAllocations`, `HandleLeaks`, and `LockStuffAndStopTheWorld`.

## Integration points
This is the shared implementation consumed by standalone LSan and by tool-integrated LSan modes. Interceptors and at-exit hooks eventually call `DoLeakCheck()` or `DoRecoverableLeakCheckVoid()`, while embedders can influence behavior through weak hooks such as `__lsan_default_options`, `__lsan_is_turned_off`, and `__lsan_default_suppressions`.

## Risks
Pointer scanning is heuristic: alignment filtering, poisoned-memory filtering, top-byte/tag stripping, and architecture-specific pointer checks can all trade false positives against false negatives. Unsuspended threads, detached-thread fallback scanning, and the indirect-leak suppression rerun limit can also affect accuracy. The non-`CAN_SANITIZE_LEAKS` build path becomes a no-op, so enablement mistakes silently disable leak checking.

## Test/build signals
`#if CAN_SANITIZE_LEAKS` gates the real implementation; the fallback build exports stubs. Runtime behavior is strongly driven by `LSAN_OPTIONS`-style flags such as `tries`, `report_objects`, `thread_suspend_fail`, and the logging toggles, and the file emits explicit debugging hints for `verbosity=1:log_threads=1` when stop-the-world fails.
