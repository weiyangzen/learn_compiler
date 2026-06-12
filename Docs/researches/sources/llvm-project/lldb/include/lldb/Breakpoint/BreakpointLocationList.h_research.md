# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointLocationList.h

## Purpose
Declares the per-breakpoint location list. It assigns location IDs and enforces uniqueness by `Address` for the locations owned by a single logical breakpoint.

## Important APIs/Data Structures
`BreakpointLocationList` stores owner reference, vector sorted by ID, address-to-location map keyed by `Address::ModulePointerAndOffsetLessThanFunctionObject`, recursive mutex, next location ID, and optional new-location recorder. APIs include find by address/ID/index, module filtering, `AddLocation`, `RemoveLocation`, `RemoveInvalidLocations`, site clearing/resolution, hit-count aggregation/reset, `ShouldStop`, descriptions, and recording of newly created locations.

## Control Flow
Resolvers call protected creation/add APIs through `Breakpoint`. Existing addresses return existing locations; new addresses receive IDs and may be recorded for event reporting. Module unload/architecture changes compact or remove invalid locations.

## Dependencies
Depends on `Address`, `BreakpointLocationCollection`, `Module`, `ArchSpec`, recursive mutexes, and LLDB shared-pointer aliases.

## Integration Points
`Breakpoint` owns this list and is the main friend. `BreakpointResolver` populates it, `BreakpointSite` processing queries it by location ID, and module-management paths use the invalid-location cleanup.

## Risks
Address uniqueness relies on module pointer plus offset ordering, so deleted/replaced modules must be handled carefully. The list has special recording state for event generation that callers must start/stop correctly.

## Test/Build Signals
Multi-location breakpoint tests, duplicate-address resolution tests, module unload/reload tests, and location-specific hit-count tests validate this layer.
