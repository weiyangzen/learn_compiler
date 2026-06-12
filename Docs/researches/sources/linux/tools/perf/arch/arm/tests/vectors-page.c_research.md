# Research: sources/linux/tools/perf/arch/arm/tests/vectors-page.c

## Purpose
Defines an ARM perf test that verifies the kernel vectors page mapping is present.

## Important APIs/Data Structures
- `VECTORS__MAP_NAME` is `[vectors]`.
- `test__vectors_page()` searches process maps for that mapping.
- `DEFINE_SUITE("Vectors page", vectors_page)` registers the suite.

## Control Flow
The test calls `find_map()` for `[vectors]`. If absent, it reports an error suggesting `CONFIG_KUSER_HELPERS`; otherwise it returns `TEST_OK`.

## Dependencies
Uses perf test framework, debug/error output, Linux compiler annotations, and `util/find-map.c` included directly.

## Integration Points
Registered in ARM `arch_tests[]` and run by `perf test` on ARM.

## Risks
The test is configuration-sensitive; kernels without KUSER helpers may fail intentionally. Direct inclusion of a C helper ties this test to that utility implementation.

## Test/Build Signals
Pass means `[vectors]` appears in maps. Failure prints `[vectors] not found, is CONFIG_KUSER_HELPERS enabled?`.
