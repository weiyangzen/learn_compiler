# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointLocation.h

## Purpose
Declares a concrete resolved instance of a logical breakpoint. A location binds a breakpoint to one address or to a facade placeholder and owns location-specific options, hit counts, condition state, and a possible process breakpoint site.

## Important APIs/Data Structures
`BreakpointLocation` exposes address/load-address access, owner/target access, `WasHit`, `ShouldStop`, enabled/ignore/auto-continue/callback/condition/thread controls, site resolution/clearing, descriptions, option inheritance, thread validation, indirect/re-exported markers, equivalence checks, and preferred line-entry support. State includes `Address m_address`, owner reference, optional `BreakpointOptions`, `BreakpointSiteSP`, condition mutex/hash, hit counter, location ID, preferred line entry, validity, and facade flag.

## Control Flow
Resolvers create locations through `BreakpointLocationList`; process code resolves them to breakpoint sites when modules are loaded. On a hit, the site asks constituent locations whether to stop; a location bumps and checks hit/ignore counts, evaluates preconditions/conditions, validates thread filters, invokes callbacks, and can redirect attribution to a facade location.

## Dependencies
Depends on `BreakpointOptions`, `StopCondition`, `StoppointHitCounter`, `Address`, `LineEntry`, `UserID`, mutexes, optional values, and LLDB process/thread/target abstractions.

## Integration Points
Owned by `BreakpointLocationList`, grouped by `BreakpointLocationCollection`, attached to `BreakpointSite`, and queried by stop-info code. `Breakpoint` and `Process` are friends for construction/site management and event emission.

## Risks
Condition compilation/evaluation is synchronized but can be expensive and process-dependent. Option inheritance can be subtle because location options only override selected kinds. Site resolution must account for indirect functions, deleted sections, and module replacement.

## Test/Build Signals
Breakpoint hit tests, ignore-count tests, thread-specific breakpoints, conditional breakpoints, command callbacks, inline preferred line-entry behavior, and module reload tests are the main runtime signals.
