# Research: sources/linux/tools/perf/util/map.h

## Purpose
`map.h` defines the `struct map` interface used to represent one mapped address interval and its backing DSO. It exposes address conversion helpers, reference-count helpers, symbol lookup APIs, map classification, and mutable setters used by `maps.c` and `machine.c`.

## Important APIs/Data Structures
- `struct map` contains start/end, page offset, relocation, DSO pointer, refcount, protection, flags, mapping type, and state bits.
- `enum mapping_type` distinguishes DSO-offset mapping from identity mapping.
- Inline helpers expose core fields through `RC_CHK_ACCESS()`.
- `map__map_ip()` and `map__unmap_ip()` convert memory IPs and DSO relative IPs depending on mapping type.
- Symbol iteration macros wrap DSO symbol iteration and name lookup.
- Constructors, destructors, load, clone, printing, source-line, symbol lookup, and fixup functions are declared.

## Control Flow
Most header logic is inline access and conversion. For DSO mappings, memory IP to DSO RIP is `ip - start + pgoff`, and reverse conversion is `rip + start - pgoff`; identity mappings return the input. Setter helpers update refcount-protected fields used during map creation, overlap repair, and kernel map adjustment.

## Dependencies
- Uses Linux refcount, list, rb-tree, compiler, and type headers.
- Uses perf's runtime reference checking from `internal/rc_check.h`.
- Forward-declares `dso`, `maps`, `machine`, `symbol`, `thread`, and `dso_id`.

## Integration Points
- Consumed by `map.c` for implementation, `maps.c` for collection management, and `machine.c` for event-derived maps.
- `map_symbol.h` stores references to maps alongside symbols.
- `llvm.c` and source-line paths rely on objdump conversion declarations.

## Risks
- Many callers mutate map bounds with inline setters; they must hold the appropriate maps lock when the map is stored in a `maps` collection.
- Identity mappings deliberately bypass DSO offset translation and can produce different lookup semantics.
- The symbol iteration macros require a loaded/non-NULL DSO and do not enforce that precondition themselves.

## Test/Build Signals
- Compile coverage should exercise RC checking enabled and disabled configurations.
- Unit tests should validate `map__map_ip()` and `map__unmap_ip()` for both mapping types.
- API users should be tested for proper refcounting through `map__get()`, `map__put()`, and `map__zput()`.
