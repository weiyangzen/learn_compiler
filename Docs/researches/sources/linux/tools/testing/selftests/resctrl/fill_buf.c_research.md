# Research: sources/linux/tools/testing/selftests/resctrl/fill_buf.c

## Purpose
This file provides the built-in memory/cache pressure benchmark used by resctrl tests, including buffer allocation, cache-line flushing, and repeated cache reads.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `CL_SIZE`, `PAGE_SIZE`, `MB`, `FILL_IDX_MULT`, `sb`, `cl_flush`, `mem_flush`, `fill_one_span_read`, `fill_cache_read`, `get_fill_buf_size`.

## Control Flow
Allocates an aligned buffer, optionally flushes cache lines, then walks cache-line-sized offsets in a pseudo-random span order to force stable memory/cache traffic while preventing optimization via value_sink.

## Dependencies
- headers `<stdio.h>`, `<unistd.h>`, `<stdlib.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<inttypes.h>`, `<string.h>`, `"resctrl.h"`.
- resctrl filesystem, sysfs CPU/cache metadata, perf events, and kselftest result APIs.

## Integration Points
- shared `resctrl.h` test descriptors and callbacks, `/sys/fs/resctrl`, `/sys/devices/system/cpu`, perf_event_open, and kselftest reporting.

## Risks
- results are hardware- and topology-dependent; offline CPUs, SNC, noisy memory traffic, and unavailable PMUs can cause skips or false failures.

## Test/Build Signals
- built as `resctrl_tests`; runtime reports via ksft_test_result/skip and result files such as `result_mbm`, `result_mba`, `result_cmt`, or `result_cat`.
