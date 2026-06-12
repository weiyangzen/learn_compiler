# Research: sources/linux/tools/testing/memblock/tests/alloc_exact_nid_api.c

## Purpose
This file tests exact-NUMA-node memblock allocation behavior. It validates that exact-node allocations succeed only within the requested node and fail rather than falling back when the requested node cannot satisfy the allocation.

## Important APIs/data structures
- `memblock_alloc_exact_nid_checks()` is the public runner declared in `alloc_exact_nid_api.h`.
- `__memblock_alloc_exact_nid_numa_checks()` runs the NUMA-only exact-node scenarios when `CONFIG_NUMA` enables the wrapper.
- `FUNC_NAME` labels the suite as the exact-NID allocation variant.
- The file uses `setup_numa_memblock()` fractions, `memblock_reserve()`, `memblock.reserved.regions[]`, and node IDs attached to `memblock.memory.regions[]`.

## Control flow
The public runner resets test prefixes and memblock attributes, initializes dummy physical memory, invokes `memblock_alloc_exact_nid_range_checks()` from the NID range suite, then invokes `memblock_alloc_exact_nid_numa_checks()`. The NUMA runner executes top-down and bottom-up exact-node cases: simple fit, partially reserved node, split ranges, no-overlap ranges, small-node failure, fully reserved node failure, high split range, large region, full merge, and all-reserved split cases.

## Dependencies
The file depends on `alloc_exact_nid_api.h`, `alloc_nid_api.h` behavior for shared exact range checks, `common.h` helpers, `CONFIG_NUMA` wrappers, and core memblock allocation/reservation APIs. It assumes the common NUMA setup uses `NUMA_NODES` contiguous fake regions over the dummy memory block.

## Integration points
This suite complements `alloc_nid_api.c`: the non-NUMA range behavior is reused through `memblock_alloc_exact_nid_range_checks()`, while this file owns exact-node NUMA placement and no-fallback expectations. The header hides NUMA-specific execution behind an inline no-op when NUMA is disabled.

## Risks
The assertions are sensitive to exact reserved-region order, fallback semantics, node fraction math, and the interaction between top-down/bottom-up search order and split node ranges. If `movable_node` handling changes in `setup_numa_memblock()`, hotplug filtering can alter which node memory is allocatable.

## Test/build signals
Build signals include successful linkage against the NID range helper and availability of NUMA wrappers. Runtime failure signals are assertions for wrong node placement, unexpected fallback allocation, incorrect reserved merge/count/total size, or failed allocation where an exact-node fit exists.
