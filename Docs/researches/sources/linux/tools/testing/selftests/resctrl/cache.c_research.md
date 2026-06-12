# Research: sources/linux/tools/testing/selftests/resctrl/cache.c

## Purpose
This file implements cache occupancy and perf-event helper routines used by CAT and CMT tests to measure LLC misses or occupancy and print cache summaries.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `perf_event_attr_initialize`, `perf_event_reset_enable`, `perf_event_initialize_read_format`, `perf_open`, `get_llc_occu_resctrl`, `print_results_cache`, `perf_event_measure`, `measure_llc_resctrl`, `show_cache_info`.

## Control Flow
Initializes perf_event_attr/read formats, opens and controls perf events, reads LLC occupancy from resctrl monitor files or perf read data, appends measurement rows, and formats cache result summaries.

## Dependencies
- headers `<stdint.h>`, `"resctrl.h"`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
