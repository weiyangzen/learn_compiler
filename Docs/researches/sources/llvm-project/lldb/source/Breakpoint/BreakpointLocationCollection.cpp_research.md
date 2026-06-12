# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointLocationCollection.cpp

## Purpose

`BreakpointLocationCollection.cpp` implements a thread-safe collection of breakpoint locations used for stop attribution, event payloads, module queries, and temporary location sets. It can optionally preserve owning breakpoints to keep locations alive.

## Important APIs and Data Structures

- `BreakpointLocationCollection` stores `m_break_loc_collection`, `m_collection_mutex`, `m_preserving_bkpts`, and a preserved-breakpoint map keyed by breakpoint/location IDs.
- APIs include `Add()`, `Remove()`, `FindByIDPair()`, `GetByIndex()`, `ShouldStop()`, `ValidForThisThread()`, `IsInternal()`, `GetDescription()`, and assignment.
- `BreakpointIDPairMatches` provides predicate-based ID pair lookup.

## Control Flow

`Add()` avoids duplicate breakpoint/location ID pairs and, when preservation is enabled, stores the owning breakpoint. `Remove()` deletes both the collection entry and preserved owner entry. `ShouldStop()` iterates carefully because location callbacks may remove or delete entries; it asks each location whether to stop and records either the facade location or original location in an output collection.

## Dependencies

The file depends on `Breakpoint`, `BreakpointLocation`, `ModuleList`, `Thread`, `ThreadSpec`, streams, and recursive mutex synchronization.

## Integration Points

This collection appears in breakpoint event data, stop processing, module load/unload bookkeeping, and replacement logic. It is how multiple locations are grouped when a stop or event involves more than one breakpoint location.

## Risks

Iteration during `ShouldStop()` must tolerate mutation and deletion. Preserving mode must keep the map synchronized with the collection or assertions fire. Assignment copies location pointers but does not copy the preserved-breakpoint map, so preserving semantics require care.

## Test/Build Signals

Build signals include breakpoint collection compilation. Runtime signals include duplicate suppression, preserving-mode lifetime behavior, remove-by-ID correctness, stop attribution with facade locations, mutation during callback handling, thread filtering, internal-location detection, and event description output.
