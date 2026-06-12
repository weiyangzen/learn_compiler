# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointLocation.cpp

## Purpose

`BreakpointLocation.cpp` implements a concrete breakpoint location: the address-specific state that can install a breakpoint site in a process, evaluate conditions, run callbacks, track hits/ignore counts, enforce thread filters, and describe stop locations.

## Important APIs and Data Structures

- `BreakpointLocation` owns an `Address`, parent `Breakpoint`, location ID, optional per-location `BreakpointOptions`, hit counter, optional breakpoint site, condition expression cache, preferred line entry, and flags for facade/indirect/re-exported state.
- State APIs include `IsEnabled()`, `SetEnabled()`, `IsResolved()`, `ResolveBreakpointSite()`, `ClearBreakpointSite()`, and `SetBreakpointSite()`.
- Behavior APIs include `ShouldStop()`, `WasHit()`, `ConditionSaysStop()`, `InvokeCallback()`, `IgnoreCountShouldStop()`, `BumpHitCount()`, and `UndoBumpHitCount()`.
- Presentation APIs include `GetDescription()`, `Dump()`, and `GetSuggestedStackFrameIndex()`.

## Control Flow

Construction records the address and optionally marks indirect symbols for later resolution. Option lookups use location-specific options when a kind is set, otherwise the owning breakpoint options. Enabling resolves a process breakpoint site; disabling clears it. `ShouldStop()` rejects disabled locations, lets scripted resolvers remap to facade locations, runs synchronous callbacks, and returns the stop decision. Condition evaluation caches parsed user expressions by condition hash and execution context, then executes with breakpoints ignored and persistent results suppressed.

## Dependencies

The file depends on breakpoint options/resolvers, scripted resolver support, `StoppointCallbackContext`, `Debugger`, `Module`, expression diagnostics and user expressions, symbol context classes, `Process`, `Target`, `Thread`, `ThreadSpec`, `ValueObject`, LLDB logging, and streams.

## Integration Points

Locations are owned by `BreakpointLocationList`, installed into `Process` as `BreakpointSite` constituents, and reported through breakpoint events. They integrate with scripted breakpoints through facade locations, source/inline line-entry reporting, expression evaluation for conditions, and thread matching through `ThreadSpec`.

## Risks

Condition parsing/execution is high risk: stale parse caches, language guessing, expression errors, and thread execution policy all affect stop behavior. `ClearBreakpointSite()` returns an error when no site exists, so callers must avoid treating expected no-site states as fatal. Facade locations are always considered resolved and have different hit-count behavior. Description code depends on symbol context quality and preferred line entries for inline frames.

## Test/Build Signals

Build signals include linkage with expression, symbol, target, and breakpoint-site components. Runtime signals include enabling/disabling locations, condition true/false/error behavior, ignore count decrementing, callback synchronous/asynchronous behavior, thread filtering, scripted facade attribution, module unload site clearing, hit-count accounting, and description output for source, symbol, indirect, and inline locations.
