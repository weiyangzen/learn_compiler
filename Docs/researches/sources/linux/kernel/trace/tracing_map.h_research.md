# Research: sources/linux/kernel/trace/tracing_map.h

## Purpose

`tracing_map.h` declares the tracing map API and documents the relationship between map entries, preallocated elements, fields, variables, keys, and sorted snapshots. It is the contract consumed by tracing aggregation code and implemented by `tracing_map.c`.

## Important APIs/Data Structures

- Size limits include `TRACING_MAP_BITS_*`, `TRACING_MAP_KEYS_MAX`, `TRACING_MAP_VALS_MAX`, `TRACING_MAP_VARS_MAX`, and `TRACING_MAP_SORT_KEYS_MAX`.
- `struct tracing_map_field` represents either an atomic sum or a key offset plus comparator.
- `struct tracing_map_elt` stores fields, variables, variable-set flags, full key copy, and optional private data.
- `struct tracing_map_entry` is the hash-table slot containing a 32-bit hashed key and element pointer.
- `struct tracing_map_sort_key` and `struct tracing_map_sort_entry` drive sorted reporting.
- `struct tracing_map_ops` lets users allocate, free, clear, and initialize per-element private data.

## Control Flow

The header describes the intended setup sequence: create the map, add sum/key/variable fields, initialize the preallocated element pool, then perform insertions/lookups from tracing contexts. Sorting is separate: clients ask for a sorted list of `tracing_map_sort_entry` objects and destroy that list after reporting.

## Dependencies

The header assumes kernel types such as `atomic64_t`, `u32`, and `bool`, and it exposes function prototypes implemented in `tracing_map.c`. The array macros depend on the paged-array layout stored in `struct tracing_map_array`.

## Integration Points

Tracing clients use this header to declare maps, configure field comparators, update sums, read variables, and retrieve sorted snapshots. The callback hooks are the integration mechanism for higher-level trace features that need per-key state beyond generic sums and variables.

## Risks

The API is intentionally bounded: callers exceeding field, key, variable, or map-size limits receive setup failures. `tracing_map_insert()` is intended to run without allocation, so callers must not skip `tracing_map_init()`. The comments emphasize that direct table traversal is not the stable reporting interface; users should sort instead.

## Test/Build Signals

Build signals are primarily compile-time: users must include the header with compatible kernel type definitions and match the field-count limits. Runtime validation belongs to the implementation: add fields, initialize, insert, update sums/vars, sort, clear, and destroy without concurrent clear/destroy races.
