# Research: sources/linux/drivers/iommu/generic_pt/kunit_generic_pt.h

## Purpose
This header defines KUnit tests for the generic page-table format API itself. It checks bit helpers, range/index logic, page-size selection, entry installation/loading, contiguous entries, dirty tracking, software bits, and level traversal behavior across instantiated formats.

## Important APIs/Data Structures
The tests use `struct kunit_iommu_priv`, `struct pt_range`, `struct pt_state`, format contract functions such as `pt_load_entry()`, `pt_install_leaf_entry()`, `pt_possible_sizes()`, `pt_entry_oa_exact()`, and walker helpers from `pt_iter.h`. Helpers like `check_all_levels()` and `do_map()` prepare populated page-table levels for direct testing.

## Control Flow
The fixture initializes a format-specific generic IOMMU table, maps small pages to materialize levels, then walks levels and invokes targeted assertions. Test cases are registered in `generic_pt_test_cases`, and setup/teardown allocate and deinitialize the per-format table.

## Dependencies
It depends on `kunit_iommu.h`, `pt_iter.h`, KUnit APIs, random helpers, and the format being compiled with `GENERIC_PT_KUNIT`. It also depends on format-provided optional functions for dirty and software-bit tests.

## Integration Points
The Makefile recompiles every `iommu_<fmt>.c` with `GENERIC_PT_KUNIT=1`, causing `iommu_template.h` to include this header. Format-provided `kunit_fmt_cfgs` parameterize the test matrix.

## Risks
The tests intentionally rely on debug feature expansion and may skip or reduce scope on 32-bit systems. Because they include format code directly, preprocessor feature mismatches can change tested coverage.

## Test/Build Signals
Successful `IOMMU_PT_KUNIT_TEST` execution is the main signal. `DEBUG_GENERIC_PT` is recommended for full coverage because it enables additional runtime warnings and expands feature combinations for testing.
