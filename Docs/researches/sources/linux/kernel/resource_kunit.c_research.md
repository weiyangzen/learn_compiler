# Research: sources/linux/kernel/resource_kunit.c

## Purpose
`resource_kunit.c` provides KUnit coverage for selected APIs implemented by `resource.c` and declared through `ioport.h`. It verifies resource union/intersection helpers and checks `region_intersects()` behavior on a synthetic nested iomem tree with System RAM, holes, CXL-like windows, and nested code resources.

## Important APIs and Data Structures
- Static resources `r0` through `r4` define representative inclusive address ranges.
- `struct result` captures operand pointers, expected output range, and expected boolean return.
- `results_for_union[]` and `results_for_intersection[]` are table-driven cases checked in both operand orders.
- Helpers include `resource_do_test()`, `resource_do_union_test()`, `resource_do_intersection_test()`, `resource_test_request_region()`, and `resource_test_insert_resource()`.
- Cleanup helpers use KUnit actions: `kfree_wrapper`, `remove_free_resource()`, and `resource_test_add_action_or_abort()`.
- Test cases are registered through `resource_test_cases` and `resource_test_suite`.

## Control Flow
The union and intersection tests iterate their tables, clear a temporary `struct resource`, call `resource_union()` or `resource_intersection()`, and assert both return value and result range. Each case is repeated with reversed operands to verify symmetry.

The `region_intersects()` test first allocates a free range below `iomem_resource` with `alloc_free_mem_region()`. It then populates a nested test tree using a mix of `__request_region()` for busy System RAM and `insert_resource()` for non-busy CXL window or code-style parent resources. KUnit actions ensure resources are removed and freed even if an assertion aborts the test.

After constructing the tree, the test probes page-sized and multi-page ranges spanning RAM, holes, window boundaries, nested System RAM, nested code, and trailing uncovered space. It expects `REGION_INTERSECTS` for pure System RAM overlap or RAM plus undefined holes, `REGION_DISJOINT` for holes with no matching resource, and `REGION_MIXED` where matching and nonmatching defined resources coexist.

## Dependencies
The file depends on KUnit, `linux/ioport.h`, kernel resource helpers, `linux/sizes.h`, `linux/mm.h`, `kzalloc_obj()`, and the global `iomem_resource` tree. It also relies on `CONFIG_GET_FREE_REGION`-provided `alloc_free_mem_region()` being available for the nested resource test.

## Integration Points
This suite integrates with the kernel KUnit framework under the suite name `resource`. It exercises exported or header-visible resource helpers rather than private internals, making it a regression guard for changes in `resource.c` tree traversal, range merging, overlap classification, and cleanup behavior.

## Risks
The test mutates the global iomem resource tree, so robust cleanup is essential. It assumes a suitable free aligned hole exists under `iomem_resource`; if the environment lacks one, the test aborts early. The expected `REGION_INTERSECTS` result for RAM plus undefined memory holes is subtle and documents a specific behavior that could be accidentally changed by stricter classification logic.

## Test and Build Signals
Successful KUnit execution should report the `resource` suite passing all three cases: `resource_test_union`, `resource_test_intersection`, and `resource_test_region_intersects`. Failures point to exact mismatched return values or start/end fields for set operations, or mismatched `REGION_*` classification for resource-tree queries.
