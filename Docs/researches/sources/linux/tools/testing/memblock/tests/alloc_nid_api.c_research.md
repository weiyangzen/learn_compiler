# Research: sources/linux/tools/testing/memblock/tests/alloc_nid_api.c

## Purpose
This file tests `memblock_alloc_try_nid()`-style allocation behavior across address ranges and NUMA nodes. It covers normal NID-preferred allocation, raw allocation, exact-NID range reuse, node fallback, reservation collisions, split ranges, and bottom-up versus top-down placement.

## Important APIs/data structures
- `memblock_alloc_nid_checks()` runs normal and raw NID allocation suites.
- `memblock_alloc_exact_nid_range_checks()` configures `TEST_F_RAW | TEST_F_EXACT` and reuses the range scenarios for exact-NID callers.
- `__memblock_alloc_nid_numa_checks()` is the NUMA-specific runner.
- `get_memblock_alloc_nid_name()` labels `memblock_alloc_try_nid`, raw, and exact variants.
- The suite inspects `memblock.reserved` internals and NUMA node metadata in `memblock.memory`.

## Control flow
`memblock_alloc_nid_checks()` calls an internal runner for normal and raw flags. The internal runner resets attributes, initializes dummy memory, runs `memblock_alloc_nid_range_checks()`, then calls the NUMA wrapper from the header. Range checks cover simple fit, misaligned limits, narrow ranges, reserved-with-space, reserved-no-space, cap min/max, exact address, full merge, all reserved, and low max cases. NUMA checks cover requested-node fit, too-small nodes, fully or partially reserved nodes, fallback behavior, split low/high ranges, no-overlap ranges, large regions, all-reserved split ranges, and `memblock_alloc_node()` correct-node behavior.

## Dependencies
The file depends on `alloc_nid_api.h`, common memblock test helpers, `CONFIG_NUMA` wrapper behavior, fake NUMA layouts from `setup_numa_memblock()`, and memblock allocation APIs that accept min/max/NID inputs.

## Integration points
It is the shared base for both preferred-NID and exact-NID tests. `alloc_exact_nid_api.c` calls `memblock_alloc_exact_nid_range_checks()` so exact-NID semantics reuse this file's non-NUMA address-range scenarios while adding exact NUMA assertions separately.

## Risks
The suite is broad and highly sensitive to internal reserved-region representation, alignment rounding, allocation direction, fallback policy, and node-range fraction calculations. Because exact-NID range checks are driven by a file-global flag, incorrect flag setup would make exact tests silently exercise the wrong allocator semantics.

## Test/build signals
Runtime pass signals are assertion success across both normal and raw runs, plus optional verbose kselftest output. Failures include wrong allocation address, allocation on the wrong NUMA node, unexpected fallback or no fallback, incorrect memory zeroing for raw versus normal flags, and mismatched reserved-region counts or totals.
