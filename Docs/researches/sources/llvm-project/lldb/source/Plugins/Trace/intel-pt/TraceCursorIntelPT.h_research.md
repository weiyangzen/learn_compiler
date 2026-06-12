# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceCursorIntelPT.h

## Purpose
Declares the Intel PT implementation of LLDB's `TraceCursor`. It adapts a decoded thread item stream to the generic cursor API used for trace navigation and display.

## Important APIs/data structures
- Constructor takes thread, decoded thread, optional TSC conversion, and optional beginning-of-time nanoseconds.
- Overrides movement, item validity, id navigation, error/instruction/event access, CPU lookup, hardware clock, wall-clock time, and sync point metadata.
- Private cache fields for current `TSCRange` and `NanosecondsRange`, plus calculated flags.
- `m_pos`: signed current trace item index.

## Control flow
The cursor stores only a position and shared decoded data. Movement invalidates timing caches as needed; getters query `DecodedThread` by current index and lazily resolve timing ranges.

## Dependencies
Includes `ThreadDecoder.h`, which brings `DecodedThread` and Intel PT timing types. It derives from LLDB `TraceCursor` through included headers.

## Integration points
Used by the Intel PT trace plugin to expose decoded trace data through LLDB's common trace APIs. It is a consumer of `DecodedThread` and a provider to trace dump, navigation, and scripting clients.

## Risks
The cursor depends on `DecodedThread` item indices remaining stable. Optional timing inputs must align with decoded timing metadata; inconsistent construction can make wall-clock queries unsafe. The position is signed to support invalid negative states, while ids are unsigned user ids.

## Test/build signals
Build checks override signatures against `TraceCursor`. Functional tests should verify cursor id semantics, bounds, timing metadata, and behavior on empty decoded traces.
