# Research: sources/linux/tools/testing/selftests/resctrl/resctrl.h

## Purpose
This file defines the shared resctrl selftest ABI: constants, parameter structures, test descriptors, validation callbacks, perf helpers, and exported test instances.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `struct fill_buf_param`, `struct user_params`, `struct resctrl_test`, `struct resctrl_val_param`, `struct perf_event_read`, `RESCTRL_H`, `MB`, `RESCTRL_PATH`, `PHYS_ID_PATH`, `INFO_PATH`, `ARCH_INTEL`, `ARCH_AMD`, `ARCH_HYGON`, `snc_nodes_per_l3_cache`, ...

## Control Flow
Provides declarations, constants, or inline helpers consumed by companion test C files; runtime control flow is in the includers.

## Dependencies
- headers `<stdio.h>`, `<math.h>`, `<errno.h>`, `<sched.h>`, `<stdlib.h>`, `<unistd.h>`, `<string.h>`, `<signal.h>`, `<dirent.h>`, `<stdbool.h>`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
