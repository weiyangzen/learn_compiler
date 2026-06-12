# Research: sources/llvm-project/lldb/source/Breakpoint/Breakpoint.cpp

## Purpose

`Breakpoint.cpp` implements LLDB's core breakpoint object. It owns breakpoint options, resolver/filter pairing, names, location lists, facade locations for scripted breakpoints, module-change handling, serialization, events, descriptions, and statistics.

## Important APIs and Data Structures

- `Breakpoint` owns a `Target`, `SearchFilterSP`, `BreakpointResolverSP`, `BreakpointOptions`, `BreakpointLocationList`, facade `BreakpointLocationList`, name set, hardware flag, resolve timing, and hit counter.
- Serialization APIs include `SerializeToStructuredData()`, `CreateFromStructuredData()`, and `SerializedBreakpointMatchesNames()`.
- Location APIs include `AddLocation()`, `AddFacadeLocation()`, `FindLocationByAddress()`, `FindLocationByID()`, `GetLocationAtIndex()`, `GetNumLocations()`, and `GetNumResolvedLocations()`.
- Option APIs include enable/disable, ignore count, one-shot, auto-continue, thread filters, queue/thread names, conditions, callbacks, and preconditions.
- Event APIs include `SendBreakpointChangedEvent()` and nested `BreakpointEventData`.

## Control Flow

Construction records target/filter/resolver/options but locations are added by resolver searches. `ResolveBreakpoint()` and `ResolveBreakpointInModules()` delegate to the resolver under elapsed-time accounting, optionally recording newly added locations for events. `SetEnabled()` toggles options and resolves or clears all location sites. Module load handling reuses existing locations for seen modules and resolves unseen modules; module unload clears sites and optionally removes locations. Module replacement tries to map old and new locations by symbol context equivalence, swapping when safe and announcing true additions/removals.

Serialization writes names, hardware state, resolver, filter, and options; deserialization rebuilds resolver/filter/options and asks the target to create a breakpoint. Descriptions combine resolver/filter text, option text, counts, names, and optional location details. Events are suppressed for internal breakpoints.

## Dependencies

The file depends on breakpoint location/resolver/options/precondition classes, `Target`, `ModuleList`, `Module`, `SearchFilter`, `Section`, symbol context types, `ThreadSpec`, LLDB logging, streams, ANSI terminal helpers, structured data, and LLVM JSON.

## Integration Points

`Breakpoint` is owned by `Target` breakpoint lists, resolved by `BreakpointResolver` subclasses, installed into a `Process` through locations, and surfaced to API/CLI clients via events and descriptions. It integrates with module load/unload notifications, scripted breakpoint facade locations, breakpoint names/permissions, debugger statistics, and structured-data persistence.

## Risks

Module replacement matching is heuristic and can mis-map locations when debug info changes shape. Hardware conversion temporarily disables software sites and can leave locations disabled on failures. Event suppression for internal breakpoints must remain consistent. Serialization depends on resolver/filter/options schema keys. Location lifecycle is delicate because unload may keep locations for hit history while clearing process sites.

## Test/Build Signals

Build signals include successful linkage across breakpoint, target, symbol, and structured-data components. Runtime signals include breakpoint creation/deserialization, resolving in new modules, unload/reload behavior, hardware toggle failure handling, hit/ignore count behavior, event payload extraction, named breakpoint persistence, scripted facade location reporting, and statistics JSON generation.
