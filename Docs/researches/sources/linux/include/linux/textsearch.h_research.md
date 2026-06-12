# Research: sources/linux/include/linux/textsearch.h

## Purpose
Declares the generic kernel text-search framework used to plug in pattern-matching algorithms and search over block-oriented data.

## Important APIs/Data Structures
`struct ts_state` tracks search offset and callback-private state. `struct ts_ops` describes an algorithm with init, find, destroy, pattern accessors, module owner, and list node. `struct ts_config` binds ops, flags, data-block callbacks, and finish callback. Helpers include `textsearch_find()`, `textsearch_next()`, pattern accessors, `textsearch_prepare()`, `textsearch_destroy()`, `textsearch_find_continuous()`, `alloc_ts_config()`, and `ts_config_priv()`.

## Control Flow
An algorithm registers `ts_ops`. A user prepares a config by algorithm name and pattern, calls `textsearch_find()` to reset state and find the first match, then `textsearch_next()` for subsequent matches. The framework repeatedly invokes `get_next_block()` and calls `finish()` after each search.

## Dependencies
The header depends on list handling, slab allocation, error pointers, kernel types, and module references.

## Integration Points
Netfilter, packet classifiers, and other kernel consumers can use the framework to search skbs or streaming buffers without hard-coding a specific algorithm.

## Risks
`get_next_block()` must honor consumed-byte semantics and maintain state correctly in `ts_state::cb`. Algorithms must return `UINT_MAX` for no match. Allocation uses private payload alignment; misuse of `ts_config_priv()` can corrupt configuration.

## Test/Build Signals
Tests should cover algorithm registration, autoload flag behavior, case-insensitive searches, fragmented block callbacks, repeated `next()` calls, destroy paths, and allocation failure handling.
