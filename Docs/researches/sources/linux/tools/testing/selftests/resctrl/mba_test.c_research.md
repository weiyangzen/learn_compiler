# Research: sources/linux/tools/testing/selftests/resctrl/mba_test.c

## Purpose
This file implements the MBA test by varying memory bandwidth allocation percentages, measuring iMC and resctrl bandwidth, and checking throttling behavior.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct resctrl_test`, `RESULT_FILE_NAME`, `NUM_OF_RUNS`, `MAX_DIFF_PERCENT`, `ALLOCATION_MAX`, `ALLOCATION_MIN`, `ALLOCATION_STEP`, `mba_init`, `mba_setup`, `mba_measure`, `show_mba_info`, `check_results`, `mba_test_cleanup`, `mba_run_test`, ...

## Control Flow
Builds a resctrl_val_param with init/setup/measure callbacks, lets resctrl_val drive benchmark execution and sampling, then parses the generated result file to validate bandwidth or occupancy against configured thresholds.

## Dependencies
- headers `"resctrl.h"`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.
- manual parsing/path formatting assumes expected sysfs/resctrl file formats and bounded values.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
