# Research: sources/linux/tools/perf/util/maps.h

## Purpose
`maps.h` declares the map collection API and kernel-map metadata used by perf address resolution. It hides the internal storage of `struct maps` while exposing creation, lookup, insertion, overlap repair, iteration, and optional unwinder state accessors.

## Important APIs/Data Structures
- `struct kmap` stores kernel-map relocation symbol state, backpointer to owning maps, and a fixed-size kernel map name.
- `maps__new()`, `maps__get()`, `maps__put()`, and `maps__zput()` manage collection lifetime.
- `maps__insert()`, `maps__remove()`, `maps__fixup_overlap_and_insert()`, `maps__merge_in()`, and `maps__copy_from()` mutate collections.
- `maps__find()`, `maps__find_symbol()`, `maps__find_symbol_by_name()`, `maps__find_ams()`, and `maps__find_by_name()` resolve addresses and names.
- Optional libunwind/libdw accessors store per-map-collection unwind state.

## Control Flow
The header provides inline zero-put behavior and declares callback iteration contracts. Implementations call user callbacks once per map or remove maps for callbacks returning true. Symbol lookup functions return both symbol and optional retained map pointer when requested.

## Dependencies
- Uses Linux refcount and type headers plus `stdio.h` and `stdbool.h`.
- Forward-declares `machine`, `map`, `maps`, `ref_reloc_sym`, and `addr_map_symbol`.
- Refers to `struct unwind_libunwind_ops` under `HAVE_LIBUNWIND_SUPPORT`.

## Integration Points
- Included by `machine.h` because every machine owns kernel maps.
- Included by `map_symbol.c`, `map.c`, and `maps.c`.
- Provides the bridge from maps back to the owning `machine` through `maps__machine()`.

## Risks
- `maps__nr_maps()` and `maps__refcnt()` are marked test-only but are still public declarations.
- Callers receiving a map from lookup APIs must follow the implementation's reference ownership rules and call `map__put()`.
- Kernel `kmap` name size is fixed by `KMAP_NAME_LEN`, so extra kernel map names must be bounded.

## Test/Build Signals
- Header users should compile with both unwind feature macros on and off.
- API tests should exercise retained-map ownership from lookup and iteration callbacks.
