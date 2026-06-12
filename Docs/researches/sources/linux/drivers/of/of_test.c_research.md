# Research: sources/linux/drivers/of/of_test.c

## Purpose
`of_test.c` contains KUnit tests for core OF behavior. It verifies that a loaded DTB exposes the root node through normal lookup and global state, and it tests resource-bound arithmetic for OF address helpers.

## Important APIs/Data Structures
- Test cases: `of_dtb_root_node_found_by_path()`, `of_dtb_root_node_populates_of_root()`, `of_address_resource_bounds()`.
- Test setup: `of_dtb_test_init()` uses `of_root_kunit_skip()` and requires `CONFIG_OF_EARLY_FLATTREE`.
- Parameter data: `struct of_address_resource_bounds_case` and `of_address_resource_bounds_cases[]`.
- Test suites: `of_dtb_suite` and `of_address_suite`.

## Control Flow
The DTB suite setup skips when the environment legitimately lacks `of_root` or early flat-tree support. The root lookup test calls `of_find_node_by_path("/")`, expects a non-error node, and drops the reference. The global-root test checks `of_root` directly. The address-bounds suite uses KUnit array parameters covering zero-size ranges, normal ranges, maximum `resource_size_t` boundaries, and overflow cases. For each parameter, it calls `__of_address_resource_bounds()` and validates return code plus resource start/end/size when successful.

## Dependencies
The file depends on KUnit, OF core APIs, IO resource helpers, and `of_private.h` for `of_root_kunit_skip()` plus the exported-for-KUnit `__of_address_resource_bounds()` declaration.

## Integration Points
These tests validate assumptions used by `fdt.c`, `base.c`, and OF address code: root availability after DT initialization and safe conversion from start/size pairs to `struct resource`. The module imports the `EXPORTED_FOR_KUNIT_TESTING` namespace.

## Risks
The DTB tests are environment-sensitive; arm64/riscv ACPI boots or configurations without early flat-tree support skip rather than fail. Address-bound expectations vary with `resource_size_t` width, so the parameter table accounts for 32-bit versus wider resource types. The tested helper is declared only when KUnit is enabled.

## Test/Build Signals
The suite registers through `kunit_test_suites()`. Build requires KUnit and the exported testing namespace. Useful signals are KUnit pass/skip/fail output for `of_dtb` and `of_address`, especially overflow cases around `RESOURCE_SIZE_MAX`.
