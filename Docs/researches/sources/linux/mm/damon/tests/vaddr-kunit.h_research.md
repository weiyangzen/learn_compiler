# Research: sources/linux/mm/damon/tests/vaddr-kunit.h

## Purpose
This header contains conditional KUnit tests for DAMON virtual-address operation helpers, compiled when `CONFIG_DAMON_VADDR_KUNIT_TEST` is enabled.

## Important APIs/Data Structures
- `__link_vmas()` builds a maple tree of synthetic `struct vm_area_struct` entries.
- `damon_test_three_regions_in_vmas()` checks `__damon_va_three_regions()`.
- `damon_do_test_apply_three_regions()` checks how `damon_set_regions()` adapts existing DAMON regions to new three-region virtual-address ranges.
- The KUnit suite is named `damon-operations`.

## Control Flow
The VMA test creates synthetic mappings with large gaps and verifies that the two largest gaps are excluded from the three output regions. The remaining tests prepare existing monitoring regions, apply new three-region ranges, and assert that DAMON regions are adjusted, removed, or recreated as expected under several mapping-change scenarios.

## Dependencies
The header depends on KUnit, maple tree APIs, VMA structures, and vaddr internals from `vaddr.c`. During these tests `DAMON_MIN_REGION_SZ` is redefined to `1` to make small synthetic ranges valid.

## Integration Points
It is included at the bottom of `vaddr.c`, allowing tests to reach static helpers. The tested three-region behavior is the foundation of vaddr DAMON target initialization and periodic mapping updates.

## Risks
The tests use synthetic VMAs and do not exercise actual page table walks, access-bit clearing, hugetlb behavior, migration, or madvise actions. Maple tree allocation failure causes a skip. Because the tests are header-included, symbol-name collisions must be avoided within the including translation unit.

## Test/Build Signals
The direct signal is a passing KUnit suite named `damon-operations` when `CONFIG_DAMON_VADDR_KUNIT_TEST=y`. Compile success also verifies that vaddr internals and maple-tree VMA iteration remain compatible with the test assumptions.
