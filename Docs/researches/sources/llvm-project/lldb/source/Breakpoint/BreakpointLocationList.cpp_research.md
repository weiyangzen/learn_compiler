# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointLocationList.cpp

## Purpose

`BreakpointLocationList.cpp` implements the per-breakpoint ordered list of real breakpoint locations. It creates locations, indexes them by address and ID, resolves/clears process sites, removes stale locations, records newly added locations, and maintains compact location IDs after replacement.

## Important APIs and Data Structures

- `BreakpointLocationList` stores owning `Breakpoint &m_owner`, `m_locations`, address-to-location map, `m_next_id`, optional new-location recorder, and mutex.
- APIs include `Create()`, `AddLocation()`, `FindByID()`, `FindByAddress()`, `FindIDByAddress()`, `FindInModule()`, `GetByIndex()`, `RemoveLocation()`, `RemoveInvalidLocations()`, `ResolveAllBreakpointSites()`, `ClearAllBreakpointSites()`, `GetHitCount()`, `ResetHitCount()`, `GetNumResolvedLocations()`, `StartRecordingNewLocations()`, `StopRecordingNewLocations()`, `SwapLocation()`, and `Compact()`.

## Control Flow

`AddLocation()` first normalizes lookup by address; if absent, it creates a new `BreakpointLocation`, resolves its site immediately, marks the `new_location` out parameter, and appends it to the active recorder. Address lookup accepts section-offset addresses and tries to resolve raw load addresses through the target. Removal updates both vector and address map. Invalid-location removal drops deleted sections and module architecture mismatches.

## Dependencies

The file depends on `Breakpoint`, `BreakpointLocation`, `Module`, `Section`, `SectionLoadList`, `Target`, `ArchSpec`, LLDB logging, streams, and address utilities.

## Integration Points

`Breakpoint` delegates all real location management here. Resolvers add locations through this list, process breakpoint sites are resolved/cleared through each location, module updates query and prune locations here, and event recording uses `BreakpointLocationCollection`.

## Risks

The address map must stay synchronized with the vector on create, swap, and remove. `FindByID()` assumes the location vector remains sorted by increasing ID for `lower_bound`. Immediate site resolution can fail when no process exists, producing logged errors while still returning a location. Raw load-address normalization depends on current target load state.

## Test/Build Signals

Build signals include breakpoint location and target integration. Runtime signals include duplicate address suppression, ID lookup, load-address lookup, module filtering, resolving and clearing all sites, invalid section/architecture cleanup, new-location event recording, swap behavior during module replacement, and hit-count aggregation.
