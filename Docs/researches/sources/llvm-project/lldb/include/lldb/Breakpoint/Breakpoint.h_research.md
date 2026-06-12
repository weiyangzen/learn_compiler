# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/Breakpoint.h

## Purpose
Declares LLDB's logical breakpoint object. A `Breakpoint` combines a search filter, resolver, option set, concrete location list, optional facade locations, names, permissions, events, serialization, and statistics for one user-visible or internal breakpoint.

## Important APIs/Data Structures
`Breakpoint` derives from `Stoppoint` and `enable_shared_from_this`. Important APIs include resolution (`ResolveBreakpoint`, `ResolveBreakpointInModules`, `ModulesChanged`, `ModuleReplaced`), location management (`AddLocation`, `AddFacadeLocation`, `FindLocationByID`, `GetNumResolvedLocations`), options (`SetEnabled`, `SetIgnoreCount`, `SetOneShot`, `SetAutoContinue`, thread filters, callbacks, `SetCondition`), naming/permissions, serialization, and statistics. `BreakpointEventData` wraps breakpoint event type, breakpoint pointer, and affected locations.

## Control Flow
Targets create breakpoints with a `SearchFilter` and `BreakpointResolver`. Resolution asks the resolver/filter pair to discover addresses and add them to `m_locations`; loaded or unloaded modules trigger re-resolution or invalid-location cleanup. When a breakpoint site hits, the selected location evaluates breakpoint-level preconditions/options and location-level options before invoking callbacks and deciding whether to stop.

## Dependencies
Depends on breakpoint ID/name/options/location containers, `Stoppoint`, `SearchFilter`, `Statistics`, `Event`, `StringList`, and `StructuredData`. It forward-integrates with `Target`, `ModuleList`, `BreakpointResolver`, `BreakpointLocation`, and `BreakpointPrecondition`.

## Integration Points
`Target` owns and constructs breakpoints, `BreakpointList` stores them, resolvers add locations through friend/protected paths, process-owned `BreakpointSite`s are attached through locations, and debugger/listeners consume `BreakpointEventData`. Structured-data APIs support save/restore and copying breakpoints between targets.

## Risks
Correct behavior depends on layered option precedence, weak/shared ownership, and event timing. Facade locations can diverge from real stop sites if scripted resolvers misreport hits. Module replacement/unload paths must preserve user intent while removing stale section-backed addresses.

## Test/Build Signals
Build failures surface through many LLDB breakpoint and target users because this header is central. Runtime signals include breakpoint set/list/enable/disable/delete tests, module reload tests, scripted breakpoint tests, serialization tests, and hit-count/statistics assertions.
