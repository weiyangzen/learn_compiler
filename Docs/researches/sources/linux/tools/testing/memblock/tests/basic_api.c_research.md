# Research: sources/linux/tools/testing/memblock/tests/basic_api.c

## Purpose
This file is the core memblock API self-test suite. It validates initialization defaults and basic region operations: add, reserve, remove, free, bottom-up state, memory trimming, overlap detection, and node assignment.

## Important APIs/data structures
- `memblock_basic_checks()` is the public runner declared in `basic_api.h`.
- Scenario groups target `memblock_add()`, `memblock_add_node()`, `memblock_reserve()`, `memblock_remove()`, `memblock_free()`, `memblock_set_bottom_up()`, `memblock_trim_memory()`, `memblock_overlaps_region()`, and `memblock_set_node()`.
- Tests directly inspect `memblock.memory` and `memblock.reserved` region arrays, counters, maximum region capacity, names, `bottom_up`, and `current_limit`.
- `struct region` and `region_end()` from `common.h` are used for expected interval calculations.

## Control flow
`memblock_basic_checks()` runs grouped checks in order: initialization, add, reserve, remove, free, bottom-up, trim-memory, overlaps-region, and set-node. Each group resets or configures memblock state through common helpers, performs a memblock operation, then asserts region layout and aggregate sizes. `memblock_set_node_checks()` compiles to real node tests under NUMA and to a no-op otherwise.

## Dependencies
The file depends on `basic_api.h`, `common.h`, Linux memblock APIs, NUMA conditional compilation, and the fake physical memory constants. Many tests require the initial region array capacities defined by `INIT_MEMBLOCK_REGIONS` and `INIT_MEMBLOCK_RESERVED_REGIONS`.

## Integration points
This suite forms the baseline behavior for the more specialized allocation suites. If basic add/reserve/remove/free behavior regresses, allocation tests that inspect reserved-region state will also fail.

## Risks
The suite asserts internal canonicalization details such as sorted region arrays, merging adjacent or overlapping intervals, total-size accounting, and near-`PHYS_ADDR_MAX` boundary handling. These are useful regression checks but can be brittle if memblock internals change while preserving higher-level behavior.

## Test/build signals
Passing is assertion success from every grouped check. Failure signals include wrong initial attributes, incorrect merging or splitting, bad total sizes, wrong overlap return values, incorrect trimming around alignment boundaries, and missing NUMA node assignments when `CONFIG_NUMA` enables those checks.
