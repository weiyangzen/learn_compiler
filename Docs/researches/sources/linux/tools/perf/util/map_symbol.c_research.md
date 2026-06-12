# Research: sources/linux/tools/perf/util/map_symbol.c

## Purpose
`map_symbol.c` implements small lifetime and copy helpers for objects that pair a thread, map, and symbol, optionally with concrete address metadata. These helpers centralize refcount handling for map-symbol payloads used in samples, branches, memory records, and callchains.

## Important APIs/Data Structures
- `map_symbol__exit()` drops a `map_symbol`'s thread and map references.
- `addr_map_symbol__exit()` applies the same cleanup to the embedded `map_symbol`.
- `map_symbol__copy()` copies thread/map/symbol fields while acquiring thread and map references.
- `addr_map_symbol__copy()` copies the map-symbol reference plus address, resolved address, level, physical address, and page-size fields.

## Control Flow
Cleanup always releases the thread first through `thread__zput()` and the map through `map__zput()`. Copying takes new references to the source thread and map and copies the raw symbol pointer without refcounting, matching perf's symbol ownership model where symbols live in DSOs.

## Dependencies
- Includes `map_symbol.h`, `maps.h`, `map.h`, and `thread.h`.
- Depends on `thread__get/zput()` and `map__get/zput()` ownership contracts.

## Integration Points
- Used by `machine.c` when resolving memory samples, branch stacks, callchains, and LBR stitching.
- Used by `mem-info.c` to clone and destroy instruction/data address records.
- Provides safe transfer semantics for higher-level report structures that keep map references beyond a local address lookup.

## Risks
- Symbols are copied as raw pointers; callers must ensure the containing DSO remains alive through the map reference.
- Copying from partially initialized sources is valid only if `thread__get()` and `map__get()` tolerate NULL, as expected by their contracts.
- Exit helpers zero the pointers through zput macros for thread/map but do not clear `sym`.

## Test/Build Signals
- Refcount tests should verify that copying increments map/thread refs and exiting decrements them exactly once.
- Memory-sample and branch-stack tests should check cloned address metadata remains stable after local lookup structures are released.
