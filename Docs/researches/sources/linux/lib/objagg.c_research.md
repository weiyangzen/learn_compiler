# Research: sources/linux/lib/objagg.c

## Purpose
`objagg.c` implements an object aggregation manager that groups caller-defined objects into root objects and delta objects using caller-provided aggregation callbacks.

## Important APIs/Data Structures
- `struct objagg` owns an rhashtable, object list, root-ID allocator, callback table, and optional hints.
- `struct objagg_obj` stores the raw object bytes, parent/root relationship, callback-private data, root ID, refcount, and stats.
- `struct objagg_hints` and `struct objagg_hints_node` store precomputed placement guidance.
- Public APIs include `objagg_create()`, `objagg_destroy()`, `objagg_obj_get()`, `objagg_obj_put()`, stats helpers, and hints helpers.

## Control Flow
Object get first performs an exact rhashtable lookup. New objects try hint-based placement, then scan existing roots for a valid delta via `ops->delta_create()`, and finally become roots through `ops->root_create()`. Put decrements user stats and destroys the object when refcount reaches zero, unassigning deltas or destroying roots. Stats collection snapshots live objects or hints and sorts roots before deltas by usage. Hint creation builds a temporary graph of possible parent-child delta relationships and applies a simple greedy selection.

## Dependencies
The implementation depends on rhashtable for object lookup, IDA for root IDs, list helpers, sort, slab allocation, `linux/objagg.h`, and `trace/events/objagg.h`.

## Integration Points
Drivers or subsystems provide `struct objagg_ops` for root creation, delta checking/creation, and cleanup. Hints generated from one instance can seed a later instance so root IDs and aggregation layout are more predictable.

## Risks
All locking is delegated to callers, so concurrent get/put/stats/hints operations require external serialization. Callback failures must be handled carefully because partially created objects may already own roots, deltas, or hint refs. The greedy hint algorithm is heuristic, not globally optimal. Hints pin callback compatibility through `ops` assumptions but do not enforce every semantic detail.

## Test/Build Signals
Build coverage should include tracepoint generation and `CONFIG_OBJAGG` consumers. Tests should exercise exact reuse, root creation failure, delta assignment failure, refcounted parent lifetime, stats ordering, hint generation, and hint-assisted object creation.

