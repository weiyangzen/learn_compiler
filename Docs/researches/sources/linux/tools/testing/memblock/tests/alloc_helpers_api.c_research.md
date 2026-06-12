# Research: sources/linux/tools/testing/memblock/tests/alloc_helpers_api.c

## Purpose
This file tests helper allocation behavior for `memblock_alloc_from()`, especially minimum-address handling, alignment, and direction-specific placement when the requested lower bound is near the end of available memory.

## Important APIs/data structures
- `memblock_alloc_helpers_checks()` is the public runner declared in `alloc_helpers_api.h`.
- Scenario functions call `memblock_alloc_from(size, align, min_addr)` and inspect `memblock.reserved.regions[0]`.
- Direction wrappers use `run_top_down()`, `run_bottom_up()`, or explicit `memblock_set_bottom_up()` switches.

## Control flow
The runner resets prefixes and memblock attributes, initializes dummy physical memory, then executes five scenario groups: simple aligned lower bound, misaligned lower bound, high address, no space above the lower bound, and minimum-address cap behavior. Each group runs top-down and bottom-up variants where placement differs.

## Dependencies
The file depends on `alloc_helpers_api.h`, `common.h`, memblock allocation APIs, `SMP_CACHE_BYTES`, and size constants. It relies on `setup_memblock()` to restore one fake memory span before each scenario.

## Integration points
This suite is integrated through `memblock_alloc_helpers_checks()` and shares the same prefix and assertion infrastructure as the other memblock API suites. It targets a narrower helper API rather than the generic `memblock_alloc()` path.

## Risks
The tests encode current policy that satisfying an allocation can take priority over a strict minimum address in some high-address cases. Changes in alignment rounding, bottom-up search order, or min-address capping will surface as base-address assertion failures.

## Test/build signals
Passing tests show expected allocation pointer, zeroed memory content, reserved region base/size, reserved count, and total size. Failures are assertion aborts and optional verbose kselftest failure lines.
