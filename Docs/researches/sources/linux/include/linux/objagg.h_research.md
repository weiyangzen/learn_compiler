# Research: sources/linux/include/linux/objagg.h

## Purpose
Defines the object aggregation API, which groups raw objects into roots and deltas so drivers can share hardware or software resources when objects differ by a representable delta.

## Important APIs/data structures
`struct objagg_ops` supplies object size and callbacks for delta checking/creation/destruction and root creation/destruction. Main APIs are `objagg_create`, `objagg_destroy`, `objagg_obj_get`, `objagg_obj_put`, raw/root/delta accessors, stats APIs, and optimization-hint APIs.

## Control flow
Callers create an aggregator with callbacks, request aggregated objects for raw object values, receive either a root-backed or delta-backed object, release users with `objagg_obj_put`, optionally collect stats/hints, and destroy the aggregator after all users are gone.

## Dependencies
Depends on callback contracts and standard kernel types such as `size_t`, `bool`, and `UINT_MAX`; implementation details are intentionally opaque.

## Integration points
Integrates resource-sharing drivers with algorithmic grouping logic, especially where hardware tables can store base entries plus deltas.

## Risks
Callback semantics define correctness: an incorrect `delta_check` or stale private data can make unrelated objects share state, while lifetime mismatches in root/delta private objects can leak or double free resources.

## Test/build signals
Build signals are callback prototype matches. Runtime signals include expected root counts, stats consistency, successful hint generation, and no resource leaks across get/put cycles.
