# Research: sources/linux/tools/perf/util/map_symbol.h

## Purpose
`map_symbol.h` defines compact structs for carrying resolved address context: the thread, map, and symbol for an IP, plus optional address fields for instruction/data locations. It is a common payload type for perf samples, memory analysis, branch stacks, and callchains.

## Important APIs/Data Structures
- `struct map_symbol` stores `thread`, `map`, and `symbol` pointers.
- `struct addr_map_symbol` embeds `struct map_symbol` and adds raw address, resolved address, address level, physical address, and data page size.
- Cleanup and copy helpers are declared for both structures.

## Control Flow
The header itself has no dynamic control flow. It defines the ownership contract implemented by `map_symbol.c`: thread and map references are retained or released by helper functions, while symbols are borrowed from their DSO.

## Dependencies
- Uses `linux/types.h` for `u64`.
- Forward-declares `thread`, `maps`, `map`, and `symbol`.

## Integration Points
- Included by `mem-info.h` for instruction and data address records.
- Included by `machine.c` for address resolution, branch resolution, and callchain cursor construction.
- Shared with map and thread layers without requiring full definitions in the header.

## Risks
- The symbol pointer is non-owning, so consumers must keep the map/DSO lifetime valid.
- `al_level` is a raw char level marker; callers must interpret it consistently with address-location code.

## Test/Build Signals
- Header should compile in modules that only forward-declare map/thread/symbol.
- Copy/exit helper tests in `map_symbol.c` cover the practical ownership contract.
