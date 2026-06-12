# Research: sources/linux/tools/testing/radix-tree/tag_check.c

## Purpose
Provides comprehensive radix-tree tag/mark validation, covering simple set/clear, tree extension/contraction, gang lookup, leak checks, and randomized tag thrashing.

## Important APIs/Data Structures
Key routines include `simple_checks()`, `extend_checks()`, `contract_checks()`, `gang_check()`, `do_thrash()`, `thrash_tags()`, `single_check()`, and exported `tag_check()`. It models expected state with `NODE_ABSENT`, `NODE_PRESENT`, and `NODE_TAGGED` over `THRASH_SIZE` slots.

## Control Flow
`tag_check()` runs single, extension, contraction, leak, simple, and thrash phases. The thrash phase randomly inserts, deletes, tags, and untags entries across a million logical slots, then scans every slot and validates tagged gang lookup coherence.

## Dependencies
Depends on `test.c` helpers for item insertion/deletion/lookups, tag consistency verification, xarray marks, radix-tree gang lookup APIs, `malloc()`, `rand()`, and RCU barriers.

## Integration Points
Called by the radix-tree test suite to validate tag propagation invariants used by both legacy radix-tree tags and xarray marks.

## Risks
The exhaustive thrash scan is CPU-heavy and memory-heavy enough to be slow under sanitizers. Random operation order means failures may require reproducing the random seed/environment. Assertions abort immediately.

## Test/Build Signals
A pass completes all phases and leaves `nr_allocated` stable after RCU barriers. Build uses the radix-tree user-space harness; failures appear as assertions, aborts, or allocation/leak counters in verbose output.
