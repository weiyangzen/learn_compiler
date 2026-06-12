# Research: sources/linux/tools/testing/memblock/linux/mmzone.h

## Purpose
Defines the minimal zone and pgdat types needed by the memblock simulator.

## Important APIs/data structures
Declares `first_online_pgdat()` and `next_online_pgdat()`, macro `for_each_online_pgdat`, `enum zone_type`, constants `MAX_NR_ZONES`, `MAX_PAGE_ORDER`, `MAX_ORDER_NR_PAGES`, pageblock alignment macros, `struct zone` with `managed_pages`, and typedef `pg_data_t`.

## Control flow
`for_each_online_pgdat` iterates through pgdat objects using the two declared functions. Other content is type and macro definition.

## Dependencies
Includes `<linux/atomic.h>` and `<linux/memory_hotplug.h>` for `atomic_long_t` and hotplug state.

## Integration points
Implemented minimally by `mmzone.c`, which returns no online pgdat entries. Provides enough API for memblock code and tests to compile.

## Risks
Zone modeling is intentionally shallow. Tests depending on real zones or multiple pgdats will need a richer implementation.

## Test/build signals
Compilation and simulator execution validate that memblock paths under test do not need more mmzone behavior.
