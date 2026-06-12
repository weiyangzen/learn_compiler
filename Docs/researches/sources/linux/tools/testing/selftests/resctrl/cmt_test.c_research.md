# Research: sources/linux/tools/testing/selftests/resctrl/cmt_test.c

## Purpose
This file implements the CMT test by measuring LLC occupancy through resctrl, comparing it with expected benchmark span, and reporting pass/fail across repeated runs.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct resctrl_test`, `RESULT_FILE_NAME`, `NUM_OF_RUNS`, `MAX_DIFF`, `MAX_DIFF_PERCENT`, `CON_MON_LCC_OCCUP_PATH`, `cmt_init`, `cmt_setup`, `cmt_measure`, `show_results_info`, `check_results`, `cmt_test_cleanup`, `cmt_run_test`, `cmt_feature_check`.

## Control Flow
Builds a resctrl_val_param with init/setup/measure callbacks, lets resctrl_val drive benchmark execution and sampling, then parses the generated result file to validate bandwidth or occupancy against configured thresholds.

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
