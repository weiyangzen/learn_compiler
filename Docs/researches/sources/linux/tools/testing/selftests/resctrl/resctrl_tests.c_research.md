# Research: sources/linux/tools/testing/selftests/resctrl/resctrl_tests.c

## Purpose
This file is the resctrl selftest runner; it parses command-line options, checks CPU vendor and feature availability, mounts resctrlfs, dispatches selected tests, and reports kselftest results.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `detect_vendor`, `get_vendor`, `cmd_help`, `test_prepare`, `test_cleanup`, `test_vendor_specific_check`, `run_single_test`, `init_user_params`, `main`.

## Control Flow
Initializes defaults, parses getopt options, builds optional fill_buf parameters, sets the kselftest plan, selects enabled tests by name/group, and calls run_single_test, which prepares resctrlfs, checks features, runs the callback, reports, and cleans up.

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
