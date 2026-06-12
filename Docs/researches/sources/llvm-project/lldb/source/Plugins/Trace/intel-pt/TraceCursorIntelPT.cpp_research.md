# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceCursorIntelPT.cpp

## Purpose
Implements LLDB's trace cursor for decoded Intel PT data. It navigates a `DecodedThread` item stream and exposes instruction addresses, errors, events, CPU ids, hardware clocks, wall-clock estimates, ids, and sync point metadata.

## Important APIs/data structures
- Cursor movement: constructor, `Seek`, `Next`, `HasValue`, `GoToId`, `HasId`, `GetId`.
- Item accessors: `GetItemKind`, `GetError`, `GetLoadAddress`, `GetEventType`, `GetCPU`.
- Timing accessors: `GetHWClock`, `GetWallClockTime`, cached `GetTSCRange`, cached `GetNanosecondsRange`.
- `ClearTimingRangesIfInvalid`: invalidates cached timing ranges when movement leaves a range.

## Control flow
The constructor seeks to the last item by default. `Seek` computes a new signed item position based on beginning/end/current origins, and `Next` advances according to cursor direction from the base `TraceCursor`. Timing range lookups are lazy and cached until the cursor leaves the cached range. Wall-clock time interpolates within the current nanoseconds range using beginning-of-time and TSC conversion data.

## Dependencies
Depends on `DecodedThread`, `TraceIntelPT` timing conversion types, LLDB `TraceCursor`, LLVM `formatv`, and optional support.

## Integration points
Created by Intel PT trace code to implement generic LLDB trace cursor APIs. It consumes `DecodedThread` produced by `ThreadDecoder`/`LibiptDecoder` and serves LLDB trace dump/navigation commands.

## Risks
Several getters assume `HasValue()` and the correct item kind; callers must follow the generic cursor contract. `GetWallClockTime` dereferences optional beginning-of-time and conversion fields when a nanoseconds range exists, so those optionals must be provided consistently with decoded timing ranges. `GetSyncPointMetadata` assumes the current item has a recorded sync point offset.

## Test/build signals
Cursor tests should cover beginning/end/current seeks, forward and backward iteration, invalid ids, item-kind-specific getters, timing cache invalidation, wall-clock interpolation, CPU lookup, and sync point metadata formatting.
