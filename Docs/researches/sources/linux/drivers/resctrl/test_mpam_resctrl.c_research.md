# Research: sources/linux/drivers/resctrl/test_mpam_resctrl.c

## Purpose
This file is a KUnit test body intended to be included by `mpam_resctrl.c`. It validates MPAM memory bandwidth allocation conversion helpers, especially the fixed-point `MBW_MAX` representation, percentage conversion, granularity, and round-trip stability.

## Important APIs/data structures
`struct percent_value_case` stores reference percentage, field width, and raw MPAM value tuples. `percent_value_cases[]` provides architectural examples. `struct percent_value_test_info` caches derived conversion results. The tests exercise `mpam_set_feature()`, `mba_class_use_mbw_max()`, `get_mba_granularity()`, `get_mba_min()`, `mbw_max_to_percent()`, and `percent_to_mbw_max()`.

## Control flow
Parameterized KUnit generators feed percentage cases and all `bwa_wd` widths from 1 through 16. `__prepare_percent_value_test()` creates fake MPAM properties, enables `mpam_feat_mbw_max`, and computes both conversion directions. Individual tests then check granularity saturation, exact value-to-percent conversion, bounded percent-to-value rounding, limit handling, round-trip behavior, and aggregate rounding distribution.

## Dependencies
The file depends on KUnit, Linux bit/math helpers, and declarations from the including MPAM resctrl implementation. It is not standalone C because the top comment states it is included into `mpam_resctrl.c`.

## Integration points
It integrates with the kernel KUnit framework through `KUNIT_CASE`, `KUNIT_CASE_PARAM`, `KUNIT_ARRAY_PARAM`, and `kunit_test_suites()`. Its real production integration point is the MPAM resctrl driver code that provides the tested helpers and `struct mpam_props`.

## Risks
The reference vector set is small and not uniformly distributed, so the rounding distribution test uses broad tolerances. The tests rely on implementation details of the included MPAM file; renaming helpers or changing rounding policy will require synchronized test updates.

## Test/build signals
KUnit registration creates the `mpam_resctrl_test_suite`. Successful build requires the including MPAM compilation unit to expose all tested symbols and KUnit to be enabled in the relevant test configuration.
