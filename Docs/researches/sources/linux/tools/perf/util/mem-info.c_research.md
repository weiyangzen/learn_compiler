# Research: sources/linux/tools/perf/util/mem-info.c

## Purpose
`mem-info.c` implements reference-counted allocation, cloning, and destruction of `struct mem_info`, the object perf uses to hold resolved instruction address, data address, and memory data-source information for a sample.

## Important APIs/Data Structures
- `mem_info__new()` allocates a zeroed refcounted `mem_info`.
- `mem_info__get()` increments a reference and returns the same object.
- `mem_info__put()` decrements the refcount and frees contained map-symbol references when the count reaches zero.
- `mem_info__clone()` creates a new object and deep-copies the instruction and data `addr_map_symbol` references plus the data-source value.

## Control Flow
New objects are allocated with `zalloc()` and initialized with refcount one. Put checks `refcount_dec_and_test()`: on the final reference it calls `addr_map_symbol__exit()` for both `iaddr` and `daddr`, then frees the checked reference object. Cloning starts from a new object and uses `addr_map_symbol__copy()` so thread and map references are retained correctly.

## Dependencies
- Uses `linux/zalloc.h` and `mem-info.h`.
- Relies on `map_symbol.c` copy/exit helpers and `internal/rc_check.h` macros exposed through the header.

## Integration Points
- `machine.c` returns `struct mem_info` from `sample__resolve_mem()`.
- `mem-events.c` reads `mem_info` to format memory fields and compute c2c statistics.
- Higher-level histogram/reporting code can clone and retain memory sample context.

## Risks
- The embedded symbol pointers remain non-owning through `addr_map_symbol`, so map/DSO lifetimes must be preserved by retained map references.
- Clone returns a distinct object with refcount one; callers must not assume shared mutable state.
- `mem_info__put()` depends on callers not double-putting after `mem_info__zput()` clears their pointer.

## Test/Build Signals
- Refcount tests should cover get/put, zput, final cleanup, and clone lifetime independence.
- Memory resolution tests should verify cloned instruction/data map references remain valid after the original is released.
