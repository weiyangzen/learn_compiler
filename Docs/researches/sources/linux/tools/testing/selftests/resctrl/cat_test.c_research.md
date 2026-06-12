# Research: sources/linux/tools/testing/selftests/resctrl/cat_test.c

## Purpose
This file implements CAT and non-contiguous CAT tests by programming CBM schemata, measuring cache misses, and validating that miss rates change as allocated cache portions shrink.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct resctrl_test`, `struct resctrl_test`, `struct resctrl_test`, `RESULT_FILE_NAME`, `NUM_OF_RUNS`, `MIN_DIFF_PERCENT_PER_BIT`, `show_results_info`, `next_mask`, `check_results`, `cat_test_cleanup`, `cat_test`, `cat_run_test`, `arch_supports_noncont_cat`, `noncont_cat_run_test`, ...

## Control Flow
Finds available cache masks and size, selects a starting CBM, iteratively writes default and test schemata, performs cache warm/read measurement loops, records perf misses, then parses the result file to compare average miss deltas as the allocation shrinks.

## Dependencies
- headers `"resctrl.h"`, `<unistd.h>`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.
- manual parsing/path formatting assumes expected sysfs/resctrl file formats and bounded values.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
